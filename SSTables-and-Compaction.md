```
┌────────────────────────────────────────────────────────────────────────────┐
│  L1 (64MB)     L2 (640MB)     L3 (6.4GB)     L4 (64GB)                     │
│  ┌─────────┐   ┌─────────┐    ┌─────────┐     ┌─────────┐                  │
│  │ SST_1   │   │ SST_5   │    │ SST_9   │     │ SST_15  │                  │
│  │ Range:  │   │ Range:  │    │ Range:  │     │ Range:  │                  │
│  │[apple,  │   │[apple,  │    │[apple,  │     │[apple,  │                  │
│  │ fish]   │   │ cat]    │    │ bird]   │     │ ant]    │                  │
│  └─────────┘   └─────────┘    └─────────┘     └─────────┘                  │
│  ┌─────────┐   ┌─────────┐    ┌─────────┐     ┌─────────┐                  │
│  │ SST_2   │   │ SST_6   │    │ SST_10  │     │ SST_16  │                  │
│  │ Range:  │   │ Range:  │    │ Range:  │     │ Range:  │                  │
│  │[grape,  │   │[dog,    │    │[car,    │     │[bat,    │                  │
│  │ mouse]  │   │ house]  │    │ garden] │     │ fox]    │                  │
│  └─────────┘   └─────────┘    └─────────┘     └─────────┘                  │
│  ┌─────────┐   ┌─────────┐    ┌─────────┐                                  │
│  │ SST_3   │   │ SST_7   │    │ SST_11  │     Size-Tiered (L1-L2)          │
│  │ Range:  │   │ Range:  │    │ Range:  │     Leveled (L3+)                │
│  │[night,  │   │[ice,    │    │[hat,    │                                  │
│  │ stone]  │   │ ocean]  │    │ moon]   │                                  │
│  └─────────┘   └─────────┘    └─────────┘                                  │
│  ┌─────────┐   ┌─────────┐    ┌─────────┐                                  │
│  │ SST_4   │   │ SST_8   │    │ SST_12  │                                  │
│  │ Range:  │   │ Range:  │    │ Range:  │                                  │
│  │[tree,   │   │[paper,  │    │[nest,   │                                  │
│  │ zebra]  │   │ zoo]    │    │ zoo]    │                                  │
│  └─────────┘   └─────────┘    └─────────┘                                  │
│                                                                            │
│  KEY CHARACTERISTICS:                                                      │
│  • Each SSTable stores keys in sorted order internally                     │
│  • Range = [smallest_key, largest_key] in that SSTable                     │
│  • L1-L2: Overlapping ranges allowed (size-tiered compaction)              │
│  • L3+: Non-overlapping ranges enforced (leveled compaction)               │
│  • Bloom filters help skip SSTables during point queries                   │
│                                                                            │
│                         Compaction Process                                 │
│                                                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Compaction Scheduler (250ms interval default)                       │   │
│  │                                                                     │   │
│  │ Score = (levelSize/capacity)*0.8 + (sstCount/threshold)*0.2         │   │
│  │                                                                     │   │
│  │ If score > 1.0: Schedule compaction job                             │   │
│  │ - Merge overlapping key ranges                                      │   │
│  │ - Resolve duplicate keys (newest wins)                              │   │
│  │ - Apply tombstones for deletions                                    │   │
│  │ - Last level partitioning when capacity exceeded                    │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                  │                                         │
│                                  ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Example Compaction: L1→L2                                           │   │
│  │                                                                     │   │
│  │ Input: SST_1[apple,fish] + SST_2[grape,mouse]                       │   │
│  │ Output: SST_new[apple,mouse] (merged and sorted)                    │   │
│  │                                                                     │   │
│  │ Key merge process:                                                  │   │
│  │ apple, fish, grape, mouse → apple, fish, grape, mouse               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────────┘
```

- Immutable SSTables are organized into levels.
- L1–L2 use size-tiered compaction.
- L3+ use leveled compaction by key range.
- Concurrent compaction with configurable maximum concurrency limits.
- Compaction score is calculated using a hybrid formula `score = (levelSize / capacity) * 0.8 + (sstableCount / threshold) * 0.2` compaction is triggered when `score > 1.0`
- Cooldown period enforced between compactions to prevent resource thrashing.
- Compaction filters out redundant tombstones based on timestamp and overlapping range.
- A tombstone is dropped if it's older than the oldest active read and no longer needed in higher levels.

```
┌────────────────────────────────────────────────────────────────────────────┐
│                         SSTable Structure                                  │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  SSTable Metadata:                                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ ID: 123 | Min: "apple" | Max: "zebra" | Size: 64MB                  │   │
│  │ EntryCount: 50000 | Level: 1 | BloomFilter: Present                 │   │
│  │ Timestamp: 1609459200000 (latest timestamp based on entries)        │   │
│  │ isMerging: atomic flag | isBeingRead: atomic flag                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  File Layout:                                                              │
│                                                                            │
│  sst_123.klog (BTree for Keys)         sst_123.vlog (Values)               │
│  ┌─────────────────────────┐          ┌─────────────────────────┐          │
│  │       BTree Root        │          │    Block Manager        │          │
│  │      (Block ID: 1)      │          │                         │          │
│  │                         │          │ Block 1: [value_data_1] │          │
│  │ ┌─────────────────────┐ │          │ Block 2: [value_data_2] │          │
│  │ │ Internal Node       │ │          │ Block 3: [value_data_3] │          │
│  │ │                     │ │          │ Block 4: [value_data_4] │          │
│  │ │ Keys: [m, s]        │ │          │        ...              │          │
│  │ │ Children: [2,3,4]   │ │          │ Block N: [value_data_N] │          │
│  │ └─────────────────────┘ │          └─────────────────────────┘          │
│  │                         │                                               │
│  │ ┌─────────────────────┐ │          KLog Entry Format:                   │
│  │ │ Leaf Node (Block 2) │ │          ┌─────────────────────────────────┐  │
│  │ │                     │ │          │ struct KLogEntry {              │  │
│  │ │ apple → Block 1     │ │          │   Key: []byte                   │  │
│  │ │ cat   → Block 2     │ │          │   Timestamp: int64              │  │
│  │ │ dog   → Block 3     │ │────────▶│   ValueBlockID: int64           │  │
│  │ │ ...                 │ │          │ }                               │  │
│  │ └─────────────────────┘ │          │                                 │  │
│  │                         │          │ Special: ValueBlockID = -1      │  │
│  │ ┌─────────────────────┐ │          │ indicates deletion tombstone    │  │
│  │ │ Leaf Node (Block 3) │ │          └─────────────────────────────────┘  │
│  │ │                     │ │                                               │
│  │ │ mouse → Block 4     │ │          Bloom Filter (Optional):             │
│  │ │ rat   → Block 5     │ │          ┌─────────────────────────────────┐  │
│  │ │ snake → Block 6     │ │          │ Double Hashing (FNV-1a + FNV)   │  │
│  │ │ ...                 │ │          │ False Positive Rate: 0.01       │  │
│  │ └─────────────────────┘ │          │ Auto-sized based on entries     │  │
│  └─────────────────────────┘          └─────────────────────────────────┘  │
│                                                                            │
│  Read Path:                                                                │
│  1. Entry Count Check (skip if empty)                                      │
│  2. Range Check (Min/Max keys)                                             │
│  3. Bloom Filter Check (if enabled)                                        │
│  4. BTree Search in KLog                                                   │
│  5. Value Retrieval from VLog                                              │
│  6. MVCC Timestamp Filtering                                               │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

### SSTable Metadata
Each SSTable tracks the following main meta details:
- Min and Max keys for fast range filtering
- EntryCount (total number of valid records) used for recreating filters if need be
- Size (approximate byte size) used for when reopening levels
- Optional BloomFilter for accelerated key lookups
- Level (mainly tells us during reopening and compaction)

We only list the main meta data but there is more for internal use.

### SSTable Format
SSTables are prefix and range optimized immutable BTree's.

Structure
- **KLog** `.klog` Contains BTree with key metadata and offsets(block ids) to values within VLog
- **VLog** `.vlog` Contains actual value data in append-only format.

During lookups
- **Range check** Min/Max key range validation (skipped if outside bounds)
- **Bloom filter** Consulted first if enabled (configurable false positive rate)
- **BTree search** Key lookup in KLog BTree structure
- **Value retrieval** Actual values retrieved from VLog using block IDs from KLog entries
- **MVCC filtering** Only versions visible to read timestamp are returned

### Compaction Policy / Strategy
- **L1-L2** Size-tiered compaction for similar-sized SSTables
- **L3+** Leveled compaction based on key range overlaps
- **Concurrent execution** Configurable max concurrency with priority-based job scheduling
- **Cooldown mechanism** Prevents thrashing with configurable cooldown periods
- **Last level partitioning** When last level exceeds capacity, redistributes data to L-1 (70%) and L-2 (30%) by default

#### Compaction Scoring Formula
```
score = (levelSize / capacity) * sizeWeight + (sstableCount / threshold) * countWeight
```

- **Default weight** sizeWeight=0.8, countWeight=0.2
- **Trigger threshold** Compaction starts when score > 1.0
- **Priority-based** Higher scores get priority in the compaction queue

#### Compaction Process
- **Job scheduling** Background process evaluates all levels every `CompactorTickerInterval`
- **Priority queue** Jobs sorted by compaction score (highest first)
- **Concurrent execution** Up to `MaxCompactionConcurrency` jobs run simultaneously
- **Atomic operations** Source SSTables marked as merging, target level updated atomically
- **Active read safety** Waits for isBeingRead flag to clear before removing SSTables
- **Cleanup** Old SSTable files removed after successful compaction