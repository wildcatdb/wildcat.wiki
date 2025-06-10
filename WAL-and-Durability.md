A memtable in Wildcat is a skip list and write ahead log paired together.  Once a memtable reaches a set write buffer size the pair becomes immutable and placed into the systems flusher queue.

```
┌────────────────────────────────────────────────────────────────────────────┐
│                                                                            │
│  Active Memtable                    Immutable Memtables                    │
│  ┌─────────────────┐                ┌─────────────────┐                    │
│  │    SkipList     │                │    SkipList     │                    │
│  │   (64MB default)│                │   (flushing)    │                    │
│  │                 │                │                 │                    │
│  │ key1->val1 @TS  │                │ key2->val2 @TS  │                    │
│  │ key3->val3 @TS  │                │ key4->val4 @TS  │                    │
│  └─────────────────┘                └─────────────────┘                    │
│           │                                   │                            │
│           │ WAL Append                        │ WAL Append                 │
│           ▼                                   ▼                            │
│  ┌─────────────────┐                ┌─────────────────┐                    │
│  │     3.wal       │                │     2.wal       │                    │
│  │                 │                │                 │                    │
│  │ [TXN_ENTRY_1]   │                │ [TXN_ENTRY_5]   │                    │
│  │ [TXN_ENTRY_2]   │                │ [TXN_ENTRY_6]   │                    │
│  │ [TXN_COMMIT_1]  │                │ [TXN_COMMIT_5]  │                    │
│  │ [TXN_ENTRY_3]   │                │                 │                    │
│  └─────────────────┘                └─────────────────┘                    │
│                                                                            │
│  WAL Entry Format:                                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ TxnID | Timestamp | ReadSet | WriteSet | DeleteSet | Committed      │   │
│  │  i64  |    i64    |  Map    |   Map    |    Map    |   bool         │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Recovery Process:                                                         │
│  1.wal → 2.wal → 3.wal (chronological order)                               │
│  Consolidate transactions by ID, apply latest state                        │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

- Shared WAL per memtable; transactions append full state.
- WAL replay restores all committed and in-flight transactions (if db configured with `RecoverUncommittedTxns`)
- WALs rotate when memtables flush.
- When a successful flush occurs the corresponding WAL file is removed.