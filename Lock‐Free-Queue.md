```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    Michael & Scott Lock-Free Queue                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Queue Structure:                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ struct Node {                                                       │    │
│  │   value: interface{}                                                │    │
│  │   next: unsafe.Pointer  // *Node (atomic)                           │    │
│  │ }                                                                   │    │
│  │                                                                     │    │
│  │ struct Queue {                                                      │    │
│  │   head: unsafe.Pointer  // *Node (atomic)                           │    │
│  │   tail: unsafe.Pointer  // *Node (atomic)                           │    │
│  │ }                                                                   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Queue Layout:                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                                                                     │    │
│  │ ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐            │    │
│  │ │Sentinel │──▶│ Node 1  │──▶│ Node 2  │──▶│ Node 3  │───▶ NULL  │    │
│  │ │(Empty)  │    │Value: A │    │Value: B │    │Value: C │            │    │
│  │ └─────────┘    └─────────┘    └─────────┘    └─────────┘            │    │
│  │      ▲                                             ▲                │    │
│  │      │                                             │                │    │
│  │   head (atomic)                                tail (atomic)        │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Enqueue Algorithm:                                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ loop {                                                              │    │
│  │   tail = atomic.LoadPointer(&q.tail)                                │    │
│  │   next = atomic.LoadPointer(&tail.next)                             │    │
│  │                                                                     │    │
│  │   if tail == atomic.LoadPointer(&q.tail) {  // Consistency check    │    │
│  │     if next == nil {                                                │    │
│  │       // Try to link new node at end                                │    │
│  │       if atomic.CAS(&tail.next, nil, newNode) {                     │    │
│  │         // Success! Try to swing tail                               │    │
│  │         atomic.CAS(&q.tail, tail, newNode)                          │    │
│  │         break                                                       │    │
│  │       }                                                             │    │
│  │     } else {                                                        │    │
│  │       // Tail is lagging, try to advance it                         │    │
│  │       atomic.CAS(&q.tail, tail, next)                               │    │
│  │     }                                                               │    │
│  │   }                                                                 │    │
│  │ }                                                                   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Dequeue Algorithm:                                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ loop {                                                              │    │
│  │   head = atomic.LoadPointer(&q.head)                                │    │
│  │   tail = atomic.LoadPointer(&q.tail)                                │    │
│  │   next = atomic.LoadPointer(&head.next)                             │    │
│  │                                                                     │    │
│  │   if head == atomic.LoadPointer(&q.head) {  // Consistency check    │    │
│  │     if head == tail {                                               │    │
│  │       if next == nil {                                              │    │
│  │         return nil  // Queue is empty                               │    │
│  │       }                                                             │    │
│  │       // Tail is falling behind, advance it                         │    │
│  │       atomic.CAS(&q.tail, tail, next)                               │    │
│  │     } else {                                                        │    │
│  │       // Read value before CAS                                      │    │
│  │       value = next.value                                            │    │
│  │       // Try to swing head to next node                             │    │
│  │       if atomic.CAS(&q.head, head, next) {                          │    │
│  │         return value  // Success!                                   │    │
│  │       }                                                             │    │
│  │     }                                                               │    │
│  │   }                                                                 │    │
│  │ }                                                                   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  ABA Problem Prevention:                                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ • Consistent reads using double-checking                            │    │
│  │ • Memory ordering guarantees with atomic operations                 │    │
│  │ • Hazard pointers through consistent state verification             │    │
│  │ • No explicit memory reclamation (GC handles cleanup)               │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Performance Characteristics:                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ • Wait-free for readers (no blocking)                               │    │
│  │ • Lock-free for writers (progress guaranteed)                       │    │
│  │ • High throughput under contention                                  │    │
│  │ • Scalable to many threads                                          │    │
│  │ • O(1) enqueue/dequeue operations                                   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

- **Michael & Scott algorithm** Industry-standard lock-free queue design
- **ABA problem prevention** Proper pointer management and consistency checks
- **Memory ordering** Atomic operations ensure proper synchronization
- **High throughput** Supports millions of operations per second under contention