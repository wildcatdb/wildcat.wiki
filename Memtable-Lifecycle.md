```
┌────────────────────────────────────────────────────────────────────────────┐
│                                                                            │
│  ┌─────────────────┐     Size >= 64MB     ┌─────────────────┐              │
│  │ Active Memtable │ ───────────────────▶│ Swap Operation  │              │
│  │                 │                      │                 │              │
│  │ SkipList + WAL  │                      │ Create new      │              │
│  │                 │                      │ Active memtable │              │
│  └─────────────────┘                      └─────────────────┘              │
│                                                     │                      │
│                                                     ▼                      │
│  ┌─────────────────┐     Enqueue for Flush  ┌─────────────────┐            │
│  │ Immutable Queue │ ◀─────────────────────│ Old Memtable    │            │
│  │                 │                        │                 │            │
│  │ [Memtable 1]    │                        │ Now Immutable   │            │
│  │ [Memtable 2]    │                        │ Ready for flush │            │
│  │ [Memtable 3]    │                        └─────────────────┘            │
│  └─────────────────┘                                                       │
│          │                                                                 │
│          │ Background Flusher (1ms interval)                               │
│          ▼                                                                 │
│  ┌─────────────────┐                                                       │
│  │ Flush Process   │                                                       │
│  │                 │                                                       │
│  │ 1. Create KLog  │  ────┐                                                │
│  │ 2. Create VLog  │      │                                                │
│  │ 3. Iterate Skip │      │   ┌─────────────────┐                          │
│  │ 4. Write BTree  │      └─▶│    SSTable      │                          │
│  │ 5. Update L1    │          │                 │                          │
│  └─────────────────┘          │ sst_123.klog    │                          │
│                               │ sst_123.vlog    │                          │
│                               │ Level: 1        │                          │
│                               └─────────────────┘                          │
│                                                                            │
│  Flusher State Machine:                                                    │
│  ┌─────────┐     ┌──────────┐     ┌─────────┐     ┌─────────┐              │
│  │ Waiting │───▶│ Swapping │───▶│Flushing │───▶│Complete │              │
│  └─────────┘     └──────────┘     └─────────┘     └─────────┘              │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

- Active memtable is swapped atomically when full.
- Immutable memtables are flushed in background.
- Skip list implementation with MVCC version chains for concurrent access.