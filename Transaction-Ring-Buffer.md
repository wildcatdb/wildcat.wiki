Wildcat uses a lock-free ring buffer to manage concurrent transactions, supporting up to 65,536 simultaneous transactions (by default) with atomic operations and ABA prevention.
```
┌────────────────────────────────────────────────────────────────────────────┐
│                        Transaction Ring Buffer Architecture                │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  Ring Buffer Structure (Capacity = 8 for illustration):                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │    ┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐                         │   │
│  │    │ [0] │────│ [1] │────│ [2] │────│ [3] │                         │   │
│  │    └─────┘    └─────┘    └─────┘    └─────┘                         │   │
│  │       │                                │                            │   │
│  │       │                                │                            │   │
│  │    ┌─────┐                          ┌─────┐                         │   │
│  │    │ [7] │                          │ [4] │                         │   │
│  │    └─────┘                          └─────┘                         │   │
│  │       │                                │                            │   │
│  │       │                                │                            │   │
│  │    ┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐                         │   │
│  │    │ [6] │────│ [5] │────│ [4] │────│ [3] │                         │   │
│  │    └─────┘    └─────┘    └─────┘    └─────┘                         │   │
│  │                                                                     │   │
│  │  Mask = 7 (Capacity - 1) for efficient modulo via bitwise AND       │   │
│  │  Position = (head/tail) & mask                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  TxnSlot Structure:                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ struct TxnSlot {                                                    │   │
│  │   txn     unsafe.Pointer // *Txn pointer (atomic)                   │   │
│  │   version uint64         // Version for ABA prevention              │   │
│  │   active  uint64         // 1 if active, 0 if free (atomic)         │   │
│  │ }                                                                   │   │
│  │                                                                     │   │
│  │ Each slot can be in one of three states:                            │   │
│  │ • FREE: active=0, txn=nil                                           │   │
│  │ • CLAIMED: active=1, txn=valid pointer                              │   │
│  │ • TRANSITIONING: version incremented during state changes           │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Transaction Addition Flow:                                                │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │ Initial State (head=3, tail=1):                                     │   │
│  │                                                                     │   │
│  │    ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐               │   │
│  │    │ Slot 0  │  │ Slot 1  │  │ Slot 2  │  │ Slot 3  │               │   │
│  │    │ FREE    │  │ TXN_101 │  │ TXN_102 │  │ FREE    │               │   │
│  │    │ act=0   │  │ act=1   │  │ act=1   │  │ act=0   │               │   │
│  │    └─────────┘  └─────────┘  └─────────┘  └─────────┘               │   │
│  │         ▲                                      ▲                    │   │
│  │         │                                      │                    │   │
│  │       tail=1                                head=3                  │   │
│  │                                                                     │   │
│  │ Step 1: New transaction TXN_103 needs a slot                        │   │
│  │ Step 2: Scan from tail for free slot                                │   │
│  │ Step 3: Find Slot 3 (position 3), CAS active 0→1                    │   │
│  │ Step 4: Increment version, store transaction pointer                │   │
│  │ Step 5: Update head to position 4                                   │   │
│  │                                                                     │   │
│  │ Final State (head=4, tail=1):                                       │   │
│  │                                                                     │   │
│  │    ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐               │   │
│  │    │ Slot 0  │  │ Slot 1  │  │ Slot 2  │  │ Slot 3  │               │   │
│  │    │ FREE    │  │ TXN_101 │  │ TXN_102 │  │ TXN_103 │               │   │
│  │    │ act=0   │  │ act=1   │  │ act=1   │  │ act=1   │               │   │
│  │    └─────────┘  └─────────┘  └─────────┘  └─────────┘               │   │
│  │         ▲                                      ▲                    │   │
│  │         │                                      │                    │   │
│  │       tail=1                                 head=4                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Transaction Completion and Cleanup:                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │ When TXN_101 commits/rollbacks:                                     │   │
│  │                                                                     │   │
│  │ Step 1: Clear transaction pointer atomically                        │   │
│  │         atomic.StorePointer(&slot.txn, nil)                         │   │
│  │ Step 2: Increment version for ABA prevention                        │   │
│  │         atomic.AddUint64(&slot.version, 1)                          │   │
│  │ Step 3: Mark slot as inactive                                       │   │
│  │         atomic.StoreUint64(&slot.active, 0)                         │   │
│  │                                                                     │   │
│  │ State After TXN_101 Cleanup:                                        │   │
│  │                                                                     │   │
│  │    ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐               │   │
│  │    │ Slot 0  │  │ Slot 1  │  │ Slot 2  │  │ Slot 3  │               │   │
│  │    │ FREE    │  │ FREE    │  │ TXN_102 │  │ TXN_103 │               │   │
│  │    │ act=0   │  │ act=0   │  │ act=1   │  │ act=1   │               │   │
│  │    └─────────┘  └─────────┘  └─────────┘  └─────────┘               │   │
│  │                                                                     │   │
│  │ Next Addition Can Reuse Slot 1:                                     │   │
│  │ • Tail advancement detects inactive slots                           │   │
│  │ • Free slots are prioritized for reuse                              │   │
│  │ • Memory overhead remains constant                                  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Tail Advancement Algorithm:                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ func (rb *TxnRingBuffer) advanceTail() {                            │   │
│  │   maxAdvances := rb.capacity / 4  // Prevent infinite loops         │   │
│  │                                                                     │   │
│  │   for advances := 0; advances < maxAdvances; advances++ {           │   │
│  │     tail := atomic.LoadUint64(&rb.tail)                             │   │
│  │     head := atomic.LoadUint64(&rb.head)                             │   │
│  │                                                                     │   │
│  │     if tail >= head { break }  // Don't advance past head           │   │
│  │                                                                     │   │
│  │     pos := tail & rb.mask                                           │   │
│  │     slot := rb.buffer[pos]                                          │   │
│  │                                                                     │   │
│  │     // If slot is inactive, advance tail                            │   │
│  │     if atomic.LoadUint64(&slot.active) == 0 {                       │   │
│  │       atomic.CompareAndSwapUint64(&rb.tail, tail, tail+1)           │   │
│  │     } else {                                                        │   │
│  │       break  // Found active slot, stop advancing                   │   │
│  │     }                                                               │   │
│  │   }                                                                 │   │
│  │ }                                                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  ABA Problem Prevention:                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │ Classic ABA Problem in Concurrent Data Structures:                  │   │
│  │                                                                     │   │
│  │ Thread A: Reads pointer P pointing to value X                       │   │
│  │ Thread B: Changes P to point to Y, then back to X                   │   │
│  │ Thread A: CAS succeeds thinking nothing changed (but state changed) │   │
│  │                                                                     │   │
│  │ Wildcat's Solution Using Version Counters:                          │   │
│  │                                                                     │   │
│  │ Timeline:                                                           │   │
│  │ T1: Slot.version=5, Slot.txn=TXN_101, Slot.active=1                 │   │
│  │ T2: TXN_101 completes → version=6, txn=nil, active=0                │   │
│  │ T3: New TXN_104 claims slot → version=7, txn=TXN_104, active=1      │   │
│  │                                                                     │   │
│  │ Any stale references using old version (5 or 6) will be detected    │   │
│  │ and safely rejected, preventing corruption.                         │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Exponential Backoff with Jitter:                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ When buffer is full, new transactions use sophisticated retry:      │   │
│  │                                                                     │   │
│  │ func calculateBackoff(attempt int, baseBackoff time.Duration) {     │   │
│  │   // Exponential backoff                                            │   │
│  │   sleepTime := baseBackoff * (1 << uint(attempt))                   │   │
│  │                                                                     │   │
│  │   // Cap at maximum                                                 │   │
│  │   if sleepTime > maxBackoff {                                       │   │
│  │     sleepTime = maxBackoff                                          │   │
│  │   }                                                                 │   │
│  │                                                                     │   │
│  │   // Add jitter (± 25% randomization)                               │   │
│  │   jitter := time.Duration(rand.Int63n(int64(sleepTime / 4)))        │   │
│  │   if rand.Intn(2) == 0 {                                            │   │
│  │     sleepTime += jitter  // Add jitter                              │   │
│  │   } else {                                                          │   │
│  │     sleepTime -= jitter  // Subtract jitter                         │   │
│  │   }                                                                 │   │
│  │                                                                     │   │
│  │   time.Sleep(sleepTime)                                             │   │
│  │ }                                                                   │   │
│  │                                                                     │   │
│  │ Example Backoff Sequence (baseBackoff=1μs):                         │   │
│  │ Attempt 1: ~1μs    ± 25% jitter                                     │   │
│  │ Attempt 2: ~2μs    ± 25% jitter                                     │   │
│  │ Attempt 3: ~4μs    ± 25% jitter                                     │   │
│  │ Attempt 4: ~8μs    ± 25% jitter                                     │   │
│  │ ...                                                                 │   │
│  │ Attempt N: 100ms (maxBackoff) ± 25% jitter                          │   │
│  │                                                                     │   │
│  │ Jitter prevents thundering herd when many transactions retry        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Performance Characteristics:                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Capacity: 65,536 concurrent transactions (default)                  │   │
│  │ Allocation: O(1) amortized with tail advancement                    │   │
│  │ Lookup: O(capacity) worst case, O(1) average for ID search          │   │
│  │ Memory: Fixed overhead, no dynamic allocation during operation      │   │
│  │ Contention: Lock-free with atomic operations only                   │   │
│  │                                                                     │   │
│  │ Advantages over traditional approaches:                             │   │
│  │ • No mutex contention on transaction creation/cleanup               │   │
│  │ • Bounded memory usage regardless of transaction count              │   │
│  │ • ABA-safe pointer management                                       │   │
│  │ • Automatic slot reuse and garbage collection                       │   │
│  │ • Graceful degradation under high contention                        │   │
│  │                                                                     │   │
│  │ Use Cases:                                                          │   │
│  │ • High-frequency transaction processing                             │   │
│  │ • Real-time systems requiring predictable latency                   │   │
│  │ • Embedded systems with memory constraints                          │   │
│  │ • Multi-threaded applications needing MVCC guarantees               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```