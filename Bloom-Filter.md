Wildcat's Bloom Filter is a probabilistic data structure used to quickly check if a key is possibly present in a set, with a configurable false positive rate.  Wildcat uses bloom filters for each SSTable.  Bloom filters are kept in memory and are part of the SSTables meta data (if configured).  When there is a retrieval operation Wildcat can quickly check if a key is present in an SSTable(BTree) without having to scan.  This allows for the system to go through many sstables within each level faster than if a bloom filter is not configured per database instance.

```
┌────────────────────────────────────────────────────────────────────────────┐
│                          Wildcat Bloom Filter                              │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  Bloom Filter Structure:                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ struct BloomFilter {                                                │   │
│  │   Bitset: []int8        // Array of int8s, each storing 8 bits      │   │
│  │   Size: uint            // Total number of bits in the filter       │   │
│  │   hashFunc1: FNV-1a     // First hash function (FNV-1a)             │   │
│  │   hashFunc2: FNV        // Second hash function (FNV)               │   │
│  │   hashCount: uint       // Number of hash functions (k)             │   │
│  │ }                                                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Double Hashing Strategy:                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │ Input: "apple"                                                      │   │
│  │                                                                     │   │
│  │ ┌─────────────────┐         ┌─────────────────┐                     │   │
│  │ │   FNV-1a Hash   │         │    FNV Hash     │                     │   │
│  │ │ h1 = 12345678   │         │ h2 = 87654321   │                     │   │
│  │ └─────────────────┘         └─────────────────┘                     │   │
│  │                                                                     │   │
│  │ Double Hashing Formula: h_i(x) = (h1 + i * h2) mod m                │   │
│  │                                                                     │   │
│  │ For k=4 hash functions:                                             │   │
│  │ • h_0 = (12345678 + 0 * 87654321) % 1024 = 678                      │   │
│  │ • h_1 = (12345678 + 1 * 87654321) % 1024 = 321                      │   │
│  │ • h_2 = (12345678 + 2 * 87654321) % 1024 = 964                      │   │
│  │ • h_3 = (12345678 + 3 * 87654321) % 1024 = 607                      │   │
│  │                                                                     │   │
│  │ Positions to set: [678, 321, 964, 607]                              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Bitset Layout (1024 bits using int8 array):                               │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │ Bitset[0]     Bitset[1]     Bitset[2]     ...     Bitset[127]       │   │
│  │ ┌─────────┐   ┌─────────┐   ┌─────────┐           ┌─────────┐       │   │
│  │ │7 6 5 4 3│   │7 6 5 4 3│   │7 6 5 4 3│    ...    │7 6 5 4 3│       │   │
│  │ │2 1 0    │   │2 1 0    │   │2 1 0    │           │2 1 0    │       │   │
│  │ │0 1 0 1 0│   │1 0 0 1 1│   │0 0 1 0 1│           │1 1 0 0 1│       │   │
│  │ │1 0 1    │   │0 1 0    │   │1 0 0    │           │0 0 1    │       │   │
│  │ └─────────┘   └─────────┘   └─────────┘           └─────────┘       │   │
│  │ Bits 0-7      Bits 8-15     Bits 16-23           Bits 1016-1023     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Add Operation Flow:                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ func Add(data []byte):                                              │   │
│  │                                                                     │   │
│  │ 1. Calculate h1, h2 = getTwoHashes(data)                            │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 2. For i = 0 to hashCount-1:                                        │   │
│  │    │   position = (h1 + i*h2) % size                                │   │
│  │    │   bitset[position/8] |= 1 << (position%8)                      │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 3. Example for position 678:                                        │   │
│  │    │   byteIndex = 678 / 8 = 84                                     │   │
│  │    │   bitIndex = 678 % 8 = 6                                       │   │
│  │    │   bitset[84] |= 1 << 6  // Set bit 6                           │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Contains Operation Flow:                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ func Contains(data []byte) bool:                                    │   │
│  │                                                                     │   │
│  │ 1. Calculate h1, h2 = getTwoHashes(data)                            │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 2. For i = 0 to hashCount-1:                                        │   │
│  │    │   position = (h1 + i*h2) % size                                │   │
│  │    │   if bitset[position/8] & (1 << (position%8)) == 0:            │   │
│  │    │       return false  // Definitely NOT in set                   │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 3. return true  // MIGHT be in set (possible false positive)        │   │
│  │                                                                     │   │
│  │ False Positive Cases:                                               │   │
│  │ • All k bits set by different keys                                  │   │
│  │ • Probability: (1 - e^(-k*n/m))^k                                   │   │
│  │ • Never false negatives (if in set, always returns true)            │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Optimal Parameter Calculation:                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Input Parameters:                                                   │   │
│  │ • expectedItems (n): 10,000                                         │   │
│  │ • falsePositiveRate (p): 0.01 (1%)                                  │   │
│  │                                                                     │   │
│  │ Optimal Size (m):                                                   │   │
│  │ m = ceil(-n * ln(p) / (ln(2))²)                                     │   │
│  │ m = ceil(-10000 * ln(0.01) / 0.480)                                 │   │
│  │ m = ceil(95,851) = 95,851 bits                                      │   │
│  │                                                                     │   │
│  │ Optimal Hash Count (k):                                             │   │
│  │ k = ceil(m/n * ln(2))                                               │   │
│  │ k = ceil(95851/10000 * 0.693)                                       │   │
│  │ k = ceil(6.64) = 7 hash functions                                   │   │
│  │                                                                     │   │
│  │ Safety Adjustments:                                                 │   │
│  │ • For p < 0.01: Add 20% extra space (95,851 * 1.2 = 115,021)        │   │
│  │ • Round to next odd number: 115,023 (better distribution)           │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Hash Function Details:                                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ getTwoHashes(data []byte) (uint64, uint64):                         │   │
│  │                                                                     │   │
│  │ h1 = FNV-1a(data)     // Fast, good distribution                    │   │
│  │ h2 = FNV(data)        // Different algorithm, independent           │   │
│  │                                                                     │   │
│  │ Small Data Mixing (len < 8 bytes):                                  │   │
│  │ h2 = h2 ^ (h1 >> 13) ^ (h1 << 37)  // Prevent similarity            │   │
│  │                                                                     │   │
│  │ Coprime Guarantee:                                                  │   │
│  │ if h2 % m == 0:                                                     │   │
│  │     h2++  // Ensure h2 is not divisible by m                        │   │
│  │                                                                     │   │
│  │ Benefits:                                                           │   │
│  │ • Independent hash values reduce clustering                         │   │
│  │ • Good distribution across all bit positions                        │   │
│  │ • Maintains mathematical properties of double hashing               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  SSTable Integration:                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Read Path Optimization:                                             │   │
│  │                                                                     │   │
│  │ 1. Query: Get("somekey")                                            │   │
│  │    │                                                                │   │
│  │    ▼                                                                │   │
│  │ 2. Range Check: key ∈ [minKey, maxKey] ?                            │   │
│  │    │                            │                                   │   │
│  │    │ No                         │ Yes                               │   │
│  │    └──────────▶ Skip SSTable   │                                   │   │
│  │                                 ▼                                   │   │
│  │ 3. Bloom Filter: Contains(key) ?                                    │   │
│  │    │                            │                                   │   │
│  │    │ False (99% accurate)       │ True (maybe)                      │   │
│  │    └──────────▶ Skip SSTable   │                                   │   │
│  │                                 ▼                                   │   │
│  │ 4. BTree Search (expensive)                                         │   │
│  │    │                                                                │   │
│  │    ├─────────▶ Key Found                                           │   │
│  │    └─────────▶ False Positive (~1%)                                │   │
│  │                                                                     │   │
│  │ Performance Impact:                                                 │   │
│  │ • 99% of negative lookups skip expensive BTree search               │   │
│  │ • Memory overhead: ~10-15 bits per key                              │   │
│  │ • Lookup time: O(k) vs O(log n) for BTree                           │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```
