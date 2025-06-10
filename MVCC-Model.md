Optimistic timestamp-based Multi-Version Concurrency Control (MVCC) with Last-Write-Wins (otmvcc-lww).

```
┌───────────────────────────────────────────────────────────────────────────┐
│                                                                           │
│  Transaction 1 (TS: 1000)        Transaction 2 (TS: 2000)                 │
│  ┌─────────────────┐             ┌─────────────────┐                      │
│  │   ReadSet       │             │   ReadSet       │                      │
│  │  key1 -> 800    │             │  key2 -> 1500   │                      │
│  │  key2 -> 900    │             │                 │                      │
│  └─────────────────┘             └─────────────────┘                      │
│  ┌─────────────────┐             ┌─────────────────┐                      │
│  │   WriteSet      │             │   WriteSet      │                      │
│  │  key3 -> val3   │             │  key1 -> val1'  │                      │
│  └─────────────────┘             └─────────────────┘                      │
│  ┌─────────────────┐             ┌─────────────────┐                      │
│  │   DeleteSet     │             │   DeleteSet     │                      │
│  │  key4 -> true   │             │                 │                      │
│  └─────────────────┘             └─────────────────┘                      │
│                                                                           │
│                     Version Chain for key1                                │
│                                                                           │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                 │
│  │ Version 3    │    │ Version 2    │    │ Version 1    │                 │
│  │ TS: 2000     │──▶│ TS: 1200     │──▶│ TS: 800      │                 │
│  │ Data: val1'  │    │ Data: val1b  │    │ Data: val1a  │                 │
│  │ Type: WRITE  │    │ Type: WRITE  │    │ Type: WRITE  │                 │
│  └──────────────┘    └──────────────┘    └──────────────┘                 │
│                                                                           │
│  Read at TS=1500: Gets Version 2 (val1b)                                  │
│  Read at TS=2500: Gets Version 3 (val1')                                  │
│                                                                           │     
└───────────────────────────────────────────────────────────────────────────┘                                                   
```

- Each key stores a timestamped version chain. The timestamps used are physical nanosecond timestamps (derived from `time.Now().UnixNano())`, providing a simple yet effective global ordering for versions.  Timestamp collisions are handled through monotonic increment logic.
- Transactions read the latest version ≤ their timestamp.
- Writes are buffered and atomically committed.
- Delete operations are recorded as tombstones.