### SkipList
Wildcat's skip list serves as the core data structure for memtables, providing concurrent MVCC access with lock-free operations.

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                     Lock-Free MVCC SkipList                                     │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│  SkipList Structure (MaxLevel=16, p=0.25):                                      │
│  ┌───────────────────────────────────────────────────────────────────────────┐  │
│  │ Level 3: Header ──────────────────────────▶ Node(key=m) ───▶ NULL       │  │
│  │                                                                           │  │
│  │ Level 2: Header ─────────▶ Node(key=d) ───▶ Node(key=m) ──▶ NULL       │  │
│  │                                                                           │  │
│  │ Level 1: Header ─▶ Node(key=b) ─▶ Node(key=d) ─▶ Node(key=m) ▶        │  │
│  │                                                                           │  │
│  │ Level 0: Header ▶ Node(a) ▶ Node(b) ▶ Node(d) ▶ Node(f) ▶ Node(m) ▶ │  │
│  │          (All)    ▲                                             ▲         │  │
│  │                   │                                             │         │  │
│  │               backward                                    backward        │  │
│  │               pointers                                   pointers         │  │
│  └───────────────────────────────────────────────────────────────────────────┘  │
│                                                                                 │
│  Node Structure with MVCC:                                                      │
│  ┌──────────────────────────────────────────────────────────────────────────┐   │
│  │ struct Node {                                                            │   │
│  │   forward: [16]unsafe.Pointer   // Atomic pointers to next nodes         │   │
│  │   backward: unsafe.Pointer      // Atomic pointer to prev node           │   │
│  │   key: []byte                   // Search key                            │   │
│  │   versions: unsafe.Pointer      // Atomic pointer to version chain       │   │
│  │   mutex: sync.RWMutex          // Protects version chain updates         │   │
│  │ }                                                                        │   │
│  │                                                                          │   │
│  │ struct ValueVersion {                                                    │   │
│  │   Data: []byte                  // Value data                            │   │
│  │   Timestamp: int64              // Version timestamp                     │   │
│  │   Type: ValueVersionType        // WRITE or DELETE                       │   │
│  │   Next: *ValueVersion          // Link to older version                  │   │
│  │ }                                                                        │   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
│                                                                                 │
│  MVCC Version Chain Example:                                                    │
│  ┌──────────────────────────────────────────────────────────────────────────┐   │
│  │ Node(key="account")                                                      │   │
│  │                                                                          │   │
│  │ versions ─▶ ┌──────────────┐    ┌──────────────┐    ┌─────────────┐     │   │
│  │              │ Timestamp:   │──▶│ Timestamp:   │──▶│ Timestamp:  │     │   │
│  │              │ 3000         │    │ 2000         │    │ 1000        │     │   │
│  │              │ Data: $500   │    │ Data: $300   │    │ Data: $100  │     │   │
│  │              │ Type: WRITE  │    │ Type: WRITE  │    │ Type: WRITE │     │   │
│  │              └──────────────┘    └──────────────┘    └─────────────┘     │   │
│  │                                                                          │   │
│  │ Read at TS=2500: Returns $300                                            │   │
│  │ Read at TS=3500: Returns $500                                            │   │
│  │ Read at TS=1500: Returns $100                                            │   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
│                                                                                 │
│  Insert Algorithm:                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐        │
│  │ 1. Search path from top level down to level 0                       │        │
│  │ 2. If key exists: add new version to existing node                  │        │
│  │ 3. If new key: create node with random level (geometric dist.)      │        │
│  │ 4. Update forward pointers atomically with CAS                      │        │
│  │ 5. Update backward pointers for level 0                             │        │
│  │ 6. Retry on CAS failure (wait-free progress)                        │        │
│  │                                                                     │        │
│  │ Level generation: level = 1; while(rand() < 0.25 && level < 16)     │        │
│  │                   level++; return level;                            │        │
│  └─────────────────────────────────────────────────────────────────────┘        │
│                                                                                 │
│  Search Algorithm:                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐        │
│  │ 1. Start at header, highest level                                   │        │
│  │ 2. Move right while next.key < searchKey                            │        │
│  │ 3. Drop down one level, repeat                                      │        │
│  │ 4. At level 0, check for exact match                                │        │
│  │ 5. Find visible version ≤ readTimestamp                             │        │
│  │ 6. Return value if type=WRITE, nil if type=DELETE                   │        │
│  │                                                                     │        │
│  │ Time Complexity: O(log n) expected                                  │        │
│  └─────────────────────────────────────────────────────────────────────┘        │
│                                                                                 │
│  Iterator Support:                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐        │
│  │ • Forward: Use forward[0] pointers (level 0 chain)                  │        │
│  │ • Backward: Use backward pointers (level 0 only)                    │        │
│  │ • Range: Start/end bounds with timestamp filtering                  │        │
│  │ • Prefix: Key prefix matching with early termination                │        │
│  │ • Snapshot isolation: All iterators use consistent read timestamp   │        │
│  └─────────────────────────────────────────────────────────────────────┘        │
│                                                                                 │
│  Memory Management:                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐        │
│  │ • No explicit node deletion (append-only versions)                  │        │
│  │ • Garbage collection handles cleanup of unreachable versions        │        │
│  │ • Lock-free operations avoid memory ordering issues                 │        │
│  │ • Atomic operations ensure consistency across all levels            │        │
│  └─────────────────────────────────────────────────────────────────────┘        │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

#### MVCC Architecture
- **Version chains** Each key maintains a linked list of timestamped versions
- **Timestamp ordering** Physical nanosecond timestamps ensure global ordering
- **Lock-free access** Atomic operations enable concurrent reads and writes
- **Snapshot isolation** Readers see consistent snapshots at their read timestamp

#### Concurrency Features
- **Non-blocking reads** Readers never block, even during concurrent writes
- **Atomic writes** CAS operations ensure thread-safe modifications
- **Version visibility** Timestamp-based filtering for MVCC consistency
- **Memory ordering** Proper atomic synchronization prevents race conditions

#### Version Management
```go
type ValueVersion struct {
    Data      []byte           // Actual value data
    Timestamp int64            // Version timestamp
    Type      ValueVersionType // Write or Delete marker
    Next      *ValueVersion    // Link to previous version
}
```

#### Advanced Operations
- **Put operations** Atomic insertion with version chaining
- **Delete operations** Tombstone markers with timestamp tracking
- **Get operations** Version-aware lookups with timestamp filtering
- **Range scanning** Efficient iteration over key ranges with MVCC consistency

**Iterator Types**
```go
// Multiple specialized iterators
iterator := skiplist.NewIterator(startKey, readTimestamp)
rangeIter := skiplist.NewRangeIterator(start, end, readTimestamp)
prefixIter := skiplist.NewPrefixIterator(prefix, readTimestamp)

// All support bidirectional traversal with MVCC semantics
iter.Next()    // Forward iteration with timestamp filtering
iter.Prev()    // Backward iteration with timestamp filtering
iter.Peek()    // Non-destructive current value inspection
```

#### Performance Characteristics
- **O(log n)** average case for all operations
- **Lock-free design** High concurrency with minimal contention
- **Memory efficient** Optimized node structure with atomic pointers
- **Skip probability** Configurable level distribution (`p=0.25`)
- **Maximum levels** Bounded height (`MaxLevel=16`) for predictable performance

#### MVCC Semantics
- **Read consistency** Transactions see stable snapshots throughout their lifetime
- **Write isolation** Concurrent writes don't interfere with each other
- **Timestamp ordering** Later timestamps always override earlier ones
- **Tombstone handling** Delete operations create versioned tombstone markers
- **Garbage collection** Old versions naturally filtered by timestamp-based reads

#### Memory Layout
- **Node structure** Atomic forward pointers array + backward pointer
- **Level generation** Probabilistic level assignment with geometric distribution
- **Version chains** Per-key linked lists with atomic head pointers