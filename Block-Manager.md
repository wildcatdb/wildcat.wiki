Wildcat's block manager provides atomic high-performance file I/O with durability, and recovery features.  It is used for Wildcat's write ahead logs (WAL files), and SSTables which are btrees.  


```
┌─────────────────────────────────────────────────────────────────────────────┐
│  File Layout:                                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ Main Block Manager Header (32B)                                     │    │
│  │ ┌─────────────────────────────────────────────────────────────────┐ │    │
│  │ │ CRC | Magic       | Version | BlockSize | Allotment             │ │    │
│  │ │ u32 | u32         | u32     | u32       | u64                   │ │    │
│  │ │ ... | 0x57494C44  | 1|2     | 512       | 64                    │ │    │
│  │ └─────────────────────────────────────────────────────────────────┘ │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Block Structure (512 bytes each):                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ Block Header (32B)                                                  │    │
│  │ ┌─────────────────────────────────────────────────────────────────┐ │    │
│  │ │ CRC | BlockID | DataSize | NextBlock                            │ │    │
│  │ │ u32 | u64     | u64      | u64                                  │ │    │
│  │ └─────────────────────────────────────────────────────────────────┘ │    │
│  │                                                                     │    │
│  │ Data Section (484B)                                                 │    │
│  │ ┌─────────────────────────────────────────────────────────────────┐ │    │
│  │ │ [User Data - up to 484 bytes]                                   │ │    │
│  │ │ [Remaining space zeroed out]                                    │ │    │
│  │ └─────────────────────────────────────────────────────────────────┘ │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
```

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Block Chaining (for large data):                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ Block 5                Block 8                Block 12              │    │
│  │ ┌─────────────┐        ┌──────────────┐        ┌─────────────┐      │    │
│  │ │ NextBlock=8 │──────▶│ NextBlock=12 │──────▶│ NextBlock=0xFFFF.. │    │
│  │ │ Data[0:484] │        │ Data[484:968]│        │ Data[968:N] │      │    │
│  │ └─────────────┘        └──────────────┘        └─────────────┘      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Allocation Management:                                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                   Lock-Free Allocation Queue                        │    │
│  │                                                                     │    │
│  │ ┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐                 │    │
│  │ │ 15  │──▶│ 23  │──▶│ 31  │──▶│ 47  │──▶│ 52  │                 │    │
│  │ └─────┘    └─────┘    └─────┘    └─────┘    └─────┘                 │    │
│  │   ▲                                                                 │    │
│  │   │ Atomic Dequeue/Enqueue (Michael & Scott Algorithm)              │    │
│  │   │                                                                 │    │
│  │ Proactive Allocation:                                               │    │
│  │ • When queue reaches 50% capacity (32 blocks remaining)             │    │
│  │ • Atomic flag prevents multiple goroutines allocating               │    │
│  │ • Append 64 new blocks (Allotment) to end of file                   │    │
│  │ • Block ID 0 is reserved and never allocated                        │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  I/O Operations (Direct System Calls):                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ pread(fd, buf, count, offset)  - Atomic positioned read             │    │
│  │ pwrite(fd, buf, count, offset) - Atomic positioned write            │    │
│  │                                                                     │    │
│  │ Benefits:                                                           │    │
│  │ • No file pointer races between threads                             │    │
│  │ • Position-independent operations                                   │    │
│  │ • Better performance than seek+read/write                           │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Sync Options:                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ SyncNone: No fsync calls (fastest, least durable)                   │    │
│  │ SyncFull: fdatasync after every write (safest, slower)              │    │
│  │ SyncPartial: Background fdatasync at intervals (balanced)           │    │
│  │                                                                     │    │
│  │ Background Sync Process:                                            │    │
│  │ ┌─────────────────┐                                                 │    │
│  │ │ Sync Goroutine  │ ─── Timer ───▶ fdatasync(fd)                   │    │
│  │ │ (SyncPartial)   │ ◀── 16ns ────  Configurable                    │    │
│  │ └─────────────────┘                                                 │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

On start up of a block manager, the block manager check's if the file is empty, if so a new block manager header is created.  The block manager will then from that point verify the existing header as the file is not empty.


The block manager uses pread/pwrite system calls for atomic, position-independent operations to allow for concurrent writers to operate.

When writing blocks to the block manager, it supports multi-block data with automatic chain management.
When writing blocks the block manager uses an atomic queue-based allocation with block reuse.

#### Sync Options
You can select you durability level.
- **SyncNone** No disk synchronization (fastest, least durable)
- **SyncFull** Synchronous writes with fdatasync (safest, slower)
- **SyncPartial** Background synchronization at configurable intervals (balanced)

#### Recovery Features
CRC verification on all block reads which assists Wildcat in determining which blocks are corrupt.
The block manager scans from last block to rebuild free block allocation table on start up.