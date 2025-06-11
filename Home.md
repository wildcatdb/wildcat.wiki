<img src="https://github.com/wildcatdb/wildcat/blob/master/artwork/wildcat-logo.png" width="68px" style="float: left"/>
<h2 style="float: left;">Welcome to Wildcat</h2>

Wildcat is a high-performance embedded key-value storage engine written in Go with C interoperability. Built on LSM tree architecture with MVCC transaction control and lock-free data structures, Wildcat delivers exceptional read/write performance while maintaining immediate consistency and durability guarantees.

## What makes Wildcat different?
- Lock-free concurrency that scales with available CPU cores
- Background operations for flushing and compaction to eliminate LSM tree bottlenecks
- ACID-compliant isolation with timestamp based consistency
- Embedded design with C bindings for cross-language integration

This wiki covers Wildcat's core architectural design and implementation details. We're actively expanding the documentation, so expect improvements in organization and flow over time.