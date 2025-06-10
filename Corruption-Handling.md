Unlike storage systems that can fail catastrophically on corruption, Wildcat prioritizes availability over strict consistency.
- **Graceful Degradation** Corrupted blocks are skipped, system continues operating
- **Silent Recovery** Missing data treated as "not found" rather than fatal errors
- **Operational Visibility** Comprehensive logging for corruption detection and monitoring
- **Self-Healing** LSM-tree operations naturally remove corrupted data over time

The block manager detects corruption through CRC verification and returns specific "CRC mismatch" errors. The SSTable layer logs detailed corruption context while treating affected keys as "not found". Transactions leverage multi-source redundancy to provide natural fallbacks, allowing reads to succeed even when some data sources are corrupted.

High availability is maintained as services continue operating despite storage issues. Natural recovery occurs as compaction processes remove corrupted SSTables over time. Rich logging provides detailed corruption context for effective monitoring and alerting. Data loss is minimized through multiple LSM levels that provide redundancy for most keys.
