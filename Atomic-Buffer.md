Wildcat's Atomic Buffer is a concurrent lock-free buffer with ID/Slot-based access used for managing transactions. It provides thread-safe operations for adding, retrieving, updating, and removing items using atomic operations and compare-and-swap (CAS) primitives. The buffer maintains a fixed capacity and uses a queue of available slots for efficient memory management.
```

┌────────────────────────────────────────────────────────────────────────────┐
│                          Wildcat Atomic Buffer                             │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  Buffer Structure:                                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ struct Buffer {                                                     │   │
│  │   buffer:         []unsafe.Pointer  // Array of pointers to entries │   │
│  │   capacity:       int64             // Maximum buffer capacity      │   │
│  │   availableSlots: *queue.Queue      // Queue of available slots     │   │
│  │ }                                                                   │   │
│  │                                                                     │   │
│  │ struct entry {                                                      │   │
│  │   value: interface{}                 // Stored value                │   │
│  │ }                                                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Memory Layout (Example: Capacity = 8):                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │ buffer[0]    buffer[1]    buffer[2]    buffer[3]    ...   buffer[7] │   │
│  │ ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        ┌───────┐ │   │
│  │ │ ptr ->  │  │ ptr ->  │  │  nil    │  │ ptr ->  │   ...  │ nil   │ │   │
│  │ │ entry   │  │ entry   │  │         │  │ entry   │        │       │ │   │
│  │ └─────────┘  └─────────┘  └─────────┘  └─────────┘        └───────┘ │   │
│  │ Slot ID: 0   Slot ID: 1   Slot ID: 2   Slot ID: 3         Slot ID:7 │   │
│  │ (Occupied)   (Occupied)   (Available)  (Occupied)        (Available)│   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Available Slots Queue:                                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │ availableSlots: [2] -> [7] -> [4] -> [5]                            │   │
│  │                 ↑                                                   │   │
│  │                Next available slot                                  │   │
│  │                                                                     │   │
│  │ • Initially contains all slot IDs: [0, 1, 2, 3, 4, 5, 6, 7]         │   │
│  │ • Dequeue returns next available slot for allocation                │   │
│  │ • Enqueue returns released slots back to pool                       │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Add Operation Flow:                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ func Add(item interface{}) (int64, error):                          │   │
│  │                                                                     │   │
│  │ 1. Get available slot from queue                                    │   │
│  │    │   slot := availableSlots.Dequeue()                             │   │
│  │    │   if slot == nil: return error "no available slots"            │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 2. Create new entry with value                                      │   │
│  │    │   e := &entry{value: item}                                     │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 3. Atomically store entry pointer                                   │   │
│  │    │   atomic.StorePointer(&buffer[slot], unsafe.Pointer(e))        │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 4. Return slot ID for future reference                              │   │
│  │    │   return slot, nil                                             │   │
│  │                                                                     │   │
│  │ Example: Add("transaction_data")                                    │   │
│  │ • Gets slot 2 from availableSlots                                   │   │
│  │ • Creates entry{value: "transaction_data"}                          │   │
│  │ • Sets buffer[2] = pointer to entry                                 │   │
│  │ • Returns slot ID: 2                                                │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Get Operation Flow:                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ func Get(slot int64) (interface{}, error):                          │   │
│  │                                                                     │   │
│  │ 1. Validate slot ID range                                           │   │
│  │    │   if slot < 0 || slot >= capacity: return error                │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 2. Atomically load pointer from buffer                              │   │
│  │    │   ptr := atomic.LoadPointer(&buffer[slot])                     │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 3. Check if slot is occupied                                        │   │
│  │    │   if ptr == nil: return error "item not found"                 │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 4. Dereference and return value                                     │   │
│  │    │   e := (*entry)(ptr)                                           │   │
│  │    │   return e.value, nil                                          │   │
│  │                                                                     │   │
│  │ Example: Get(slot=2)                                                │   │
│  │ • Loads pointer from buffer[2]                                      │   │
│  │ • Dereferences to get entry.value                                   │   │
│  │ • Returns "transaction_data"                                        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Remove Operation Flow:                                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ func Remove(slot int64) error:                                      │   │
│  │                                                                     │   │
│  │ 1. Validate slot ID range                                           │   │
│  │    │   if slot < 0 || slot >= capacity: return error                │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 2. Atomically load current pointer                                  │   │
│  │    │   ptr := atomic.LoadPointer(&buffer[slot])                     │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 3. Check if slot is occupied                                        │   │
│  │    │   if ptr == nil: return error "item not found"                 │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 4. Atomically clear slot using CAS                                  │   │
│  │    │   if !atomic.CompareAndSwapPointer(&buffer[slot], ptr, nil):   │   │
│  │    │       return error "item was already removed"                  │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 5. Release slot back to available pool                              │   │
│  │    │   availableSlots.Enqueue(slot)                                 │   │
│  │                                                                     │   │
│  │ Race Condition Protection:                                          │   │
│  │ • CAS ensures only one thread can remove the item                   │   │
│  │ • If another thread removes between Load and CAS, operation fails   │   │
│  │ • Slot is only returned to pool after successful removal            │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Update Operation Flow:                                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ func Update(slot int64, newValue interface{}) error:                │   │
│  │                                                                     │   │
│  │ 1. Validate slot ID range                                           │   │
│  │    │   if slot < 0 || slot >= capacity: return error                │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 2. Create new entry with updated value                              │   │
│  │    │   newEntry := &entry{value: newValue}                          │   │
│  │    │   newPtr := unsafe.Pointer(newEntry)                           │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 3. Retry loop with CAS until success                                │   │
│  │    │   for {                                                        │   │
│  │    │     oldPtr := atomic.LoadPointer(&buffer[slot])                │   │
│  │    │     if oldPtr == nil: return error "item not found"            │   │
│  │    │                                                                │   │
│  │    │     if atomic.CompareAndSwapPointer(&buffer[slot],             │   │
│  │    │                                    oldPtr, newPtr):            │   │
│  │    │       return nil  // Success!                                  │   │
│  │    │   }                                                            │   │
│  │                                                                     │   │
│  │ Atomic Update Guarantees:                                           │   │
│  │ • No partial updates - value changes atomically                     │   │
│  │ • Consistent reads during concurrent updates                        │   │
│  │ • Retry mechanism handles concurrent modifications                  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Concurrency Control:                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Lock-Free Design Principles:                                        │   │
│  │                                                                     │   │
│  │ 1. Atomic Operations:                                               │   │
│  │    • LoadPointer: Atomically reads pointer value                    │   │
│  │    • StorePointer: Atomically writes pointer value                  │   │
│  │    • CompareAndSwapPointer: Atomic conditional update               │   │
│  │                                                                     │   │
│  │ 2. Memory Ordering:                                                 │   │
│  │    • All atomic operations provide sequential consistency           │   │
│  │    • No memory reordering across atomic boundaries                  │   │
│  │    • Prevents race conditions in multi-threaded access              │   │
│  │                                                                     │   │
│  │ 3. ABA Problem Prevention:                                          │   │
│  │    • Each slot has unique identity (slot ID)                        │   │
│  │    • CAS operations verify expected pointer value                   │   │
│  │    • Prevents incorrect updates from stale references               │   │
│  │                                                                     │   │
│  │ 4. Progress Guarantees:                                             │   │
│  │    • Lock-free: At least one thread makes progress                  │   │
│  │    • Wait-free slot allocation via queue                            │   │
│  │    • Bounded retry loops for updates                                │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Usage in Wildcat Transaction System:                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Transaction Lifecycle:                                              │   │
│  │                                                                     │   │
│  │ 1. Begin Transaction:                                               │   │
│  │    │   txn := &Txn{...}                                             │   │
│  │    │   slotID, err := txnBuffer.Add(txn)                            │   │
│  │    │   txn.Id = slotID  // Store slot ID as transaction ID          │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 2. Transaction Operations:                                          │   │
│  │    │   txn.Put(key, value)    // Modify transaction state           │   │
│  │    │   txn.Delete(key)        // Add to delete set                  │   │
│  │    │   value := txn.Get(key)  // Read with transaction isolation    │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 3. Transaction Completion:                                          │   │
│  │    │   txn.Commit()           // Apply changes to database          │   │
│  │    │   txnBuffer.Remove(slotID) // Release slot for reuse           │   │
│  │                                                                     │   │
│  │ Concurrent Access Benefits:                                         │   │
│  │ • Multiple transactions can begin simultaneously                    │   │
│  │ • Lock-free slot allocation prevents bottlenecks                    │   │
│  │ • Atomic updates ensure transaction consistency                     │   │
│  │ • Fixed capacity prevents memory exhaustion                         │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Performance Characteristics:                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Operation Complexities:                                             │   │
│  │ • Add:    O(1) amortized - depends on queue dequeue                 │   │
│  │ • Get:    O(1) constant time - direct array access                  │   │
│  │ • Update: O(1) amortized - may retry on contention                  │   │
│  │ • Remove: O(1) amortized - CAS + queue enqueue                      │   │
│  │                                                                     │   │
│  │ Memory Usage:                                                       │   │
│  │ • Fixed overhead: capacity × 8 bytes (pointer size)                 │   │
│  │ • Per-entry overhead: ~24 bytes (entry struct + interface{})        │   │
│  │ • Queue overhead: O(available_slots)                                │   │
│  │                                                                     │   │
│  │ Scalability:                                                        │   │
│  │ • Excellent read scaling - no locks or contention                   │   │
│  │ • Good write scaling - minimal CAS contention                       │   │
│  │ • Bounded capacity prevents unbounded memory growth                 │   │
│  │ • Queue operations scale with available slots                       │   │
│  │                                                                     │   │
│  │ Wildcat Configuration:                                              │   │
│  │ • Default capacity: 65,536 concurrent transactions                  │   │
│  │ • Configurable via MaxConcurrentTxns option                         │   │
│  │ • Exponential backoff on buffer full conditions                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```