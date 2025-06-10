Wildcat is designed for high-concurrency performance through lock-free data structures and asynchronous background operations. 

Unlike traditional databases that create bottlenecks under heavy concurrent load, Wildcat eliminates multi-writer contention by using atomic operations for core data structures and delegating expensive operations like flushing and compaction to background threads. This architecture allows Wildcat to scale performance with available CPU cores -- the more concurrent threads, the faster it runs.

```
┌────────────────────────────────────────────────────────────────────────────┐
│                                                                            │
│  Lock-Free Read Path:                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Reader Thread 1                Reader Thread 2                      │   │
│  │                                                                     │   │
│  │ txn1.Get("key") ──┐            txn2.Get("key") ──┐                  │   │
│  │                   │                              │                  │   │
│  │                   ▼                              ▼                  │   │
│  │ ┌─────────────────────────────────────────────────────────────────┐ │   │
│  │ │               Lock-Free SkipList                                │ │   │
│  │ │                                                                 │ │   │
│  │ │ Node: "key" ──▶ Version Chain                                  │ │   │
│  │ │ ┌──────────┐   ┌──────────┐   ┌──────────┐                      │ │   │
│  │ │ │TS: 3000  │─▶│TS: 2000  │─▶│TS: 1000  │                      │ │   │
│  │ │ │Val: v3   │   │Val: v2   │   │Val: v1   │                      │ │   │
│  │ │ │Type:WRITE│   │Type:WRITE│   │Type:WRITE│                      │ │   │
│  │ │ └──────────┘   └──────────┘   └──────────┘                      │ │   │
│  │ └─────────────────────────────────────────────────────────────────┘ │   │
│  │                   │                              │                  │   │
│  │ Read at TS=2500 ──┘            Read at TS=1500 ──┘                  │   │
│  │ Returns: v2                     Returns: v2                         │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Atomic Write Path:                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Writer Thread 1              Writer Thread 2                        │   │
│  │                                                                     │   │
│  │ txn1.Put("key", "val4")      txn2.Put("key", "val5")                │   │
│  │          │                            │                             │   │
│  │          ▼                            ▼                             │   │
│  │ ┌─────────────────┐          ┌─────────────────┐                    │   │
│  │ │ WriteSet Buffer │          │ WriteSet Buffer │                    │   │
│  │ │ key -> val4     │          │ key -> val5     │                    │   │
│  │ └─────────────────┘          └─────────────────┘                    │   │
│  │          │                            │                             │   │
│  │          │ Commit @ TS=4000           │ Commit @ TS=5000            │   │
│  │          ▼                            ▼                             │   │
│  │ ┌─────────────────────────────────────────────────────────────┐     │   │
│  │ │ Atomic Version Chain Update (CAS Operations)                │     │   │
│  │ │                                                             │     │   │
│  │ │ ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   │     │   │
│  │ │ │TS: 5000  │─▶│TS: 4000  │─▶│TS: 3000  │─▶│TS: 2000  │   │     │   │
│  │ │ │Val: v5   │   │Val: v4   │   │Val: v3   │   │Val: v2   │   │     │   │
│  │ │ │Type:WRITE│   │Type:WRITE│   │Type:WRITE│   │Type:WRITE│   │     │   │
│  │ │ └──────────┘   └──────────┘   └──────────┘   └──────────┘   │     │   │
│  │ └─────────────────────────────────────────────────────────────┘     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Background Operations:                                                    │
│  ┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐           │
│  │ Flusher Gorout..│   │Compactor Threads│   │ Sync Goroutine  │           │
│  │                 │   │                 │   │                 │           │
│  │ • Flush queue   │   │ • Job scheduler │   │ • Periodic sync │           │
│  │ • Memtable swap │   │ • Merge SSTables│   │ • WAL durability│           │
│  │ • Background    │   │ • Level manage  │   │ • Configurable  │           │
│  │   processing    │   │ • Concurrent    │   │   intervals     │           │
│  └─────────────────┘   └─────────────────┘   └─────────────────┘           │
│                                                                            │
│  Isolation Guarantees:                                                     │
│  • Read Committed: Only see committed data                                 │
│  • Snapshot Isolation: Consistent view at transaction start                │
│  • No Dirty Reads: Timestamp-based visibility                              │
│  • Repeatable Reads: Same data throughout transaction                      │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

- Wildcat uses lock-free structures where possible (e.g., atomic value swaps for memtables, atomic lru, queues, and more)
- Read and write operations are designed to be non-blocking.
- WAL appends are retried with backoff and allow concurrent writes.
- Flusher and Compactor run as independent goroutines, handling flushing and compaction in the background.
- Block manager uses per-file concurrency-safe(multi writer-reader) access and is integrated with LRU for lifecycle management. It leverages direct system calls (`pread/pwrite`) for efficient, non-blocking disk I/O.
- Writers never block; readers always see consistent, committed snapshots.
- No uncommitted state ever surfaces due to internal synchronization and timestamp-based visibility guarantees.

### Isolation Levels
Wildcat supports ACID-compliant isolation
- **Snapshot Isolation** Transactions see a consistent snapshot as of their start timestamp
- **Read Committed** Readers observe only committed versions, never intermediate uncommitted writes
- **No dirty reads** Timestamp-based MVCC prevents reading uncommitted data
- **Repeatable reads** Within a transaction, reads are consistent to the transaction's timestamp