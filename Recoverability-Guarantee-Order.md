Recovery process consists of several steps
- **WAL scanning** All WAL files are processed in chronological order (sorted by timestamp)
- **Transaction consolidation** Multiple WAL entries for same transaction ID are merged to final state
- **State restoration** Final transaction states are applied to memtables and transaction lists
- **Incomplete transaction preservation** Uncommitted transactions remain accessible via `GetTxn(id)`

#### Durability Order
- **WAL** All writes recorded atomically with full transaction details (`ReadSet`, `WriteSet`, `DeleteSet`, commit status)
- **Memtable** Writes reflected in memory immediately upon commit
- **SSTables** Memtables flushed to SSTables asynchronously via background flusher

#### Recovery Guarantees
- **Complete state restoration** All committed transactions are fully recovered
- **Incomplete transaction access** Uncommitted transactions can be inspected, committed, or rolled back
- **Timestamp consistency** WAL replay maintains correct timestamp ordering
- **Atomic recovery** Only transactions with durable WAL entries are considered recoverable