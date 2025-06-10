Wildcat's block manager provides atomic high-performance file I/O with durability, and recovery features.  It is used for Wildcat's write ahead logs (WAL files), and SSTables which are btrees.  

The block manager can chain data written to it larger than it's allowed block size which for the overall system allows for very large blocks.  The block manager can read back the chain blocks in it's chunked order.

You can find a diagram of the architecture below.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Block Manager Architecture                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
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
│                                                                             │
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

#### Core
A few of the block managers code features are
- **Direct I/O** Uses pread/pwrite system calls for atomic, position-independent operations
- **Block chaining** Supports multi-block data with automatic chain management
- **Free block management** Atomic queue-based allocation with block reuse
- **CRC verification** All blocks include CRC32 checksums for data integrity
- **Concurrent access** Thread-safe operations with lock-free design where possible

#### Block Structure
Each block has a set structure
- **Block Manager Header validation** Magic number and version verification
- **Block metadata (header)** Size, next block ID, and CRC checksums
- **Chain support** Automatic handling of data spanning multiple blocks
- **Free space tracking** Intelligent free block scanning and allocation

#### Sync Options
You can select you durability level.
- **SyncNone** No disk synchronization (fastest, least durable)
- **SyncFull** Synchronous writes with fdatasync (safest, slower)
- **SyncPartial** Background synchronization at configurable intervals (balanced)

#### Recovery Features
- **Block validation** CRC verification on all block reads which assists Wildcat in determining which blocks are corrupt.
- **Chain reconstruction** Automatic detection and handling of multi-block data
- **Free space recovery**  Scanning to rebuild free block allocation table