Wildcat's BTree provides the foundation for SSTable key storage with advanced features for range, prefix queries and bidirectional iteration.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       Immutable BTree Structure                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  BTree Layout (Order = 4, MaxKeys = 2*Order-1 = 7):                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                          Root Node (Block 1)                        │    │
│  │ ┌─────────────────────────────────────────────────────────────────┐ │    │
│  │ │ Keys: [j, s]                                                    │ │    │
│  │ │ Children: [Block2, Block3, Block4]                              │ │    │
│  │ │ IsLeaf: false                                                   │ │    │
│  │ └─────────────────────────────────────────────────────────────────┘ │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                 │                    │                    │                 │
│                 ▼                    ▼                    ▼                 │
│  ┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐  │
│  │   Leaf Block 2      │  │   Leaf Block 3      │  │   Leaf Block 4      │  │
│  │ ┌─────────────────┐ │  │ ┌─────────────────┐ │  │ ┌─────────────────┐ │  │
│  │ │Keys:[a,c,f,h,i] │ │  │ │Keys:[k,m,p,r]   │ │  │ │Keys:[t,v,x,z]   │ │  │
│  │ │Values:[v1...v5] │ │  │ │Values:[v6...v9] │ │  │ │Values:[v10..v13]│ │  │
│  │ │NextLeaf: Block3 │ │  │ │NextLeaf: Block4 │ │  │ │NextLeaf: -1     │ │  │
│  │ │PrevLeaf: -1     │ │  │ │PrevLeaf: Block2 │ │  │ │PrevLeaf: Block3 │ │  │
│  │ └─────────────────┘ │  │ └─────────────────┘ │  │ └─────────────────┘ │  │
│  └─────────────────────┘  └─────────────────────┘  └─────────────────────┘  │
│                                                                             │
│  Node Structure:                                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ struct Node {                                                       │    │
│  │   BlockID: int64                    // Storage location             │    │
│  │   IsLeaf: bool                      // Node type                    │    │
│  │   Keys: [][]byte                    // Sorted keys                  │    │
│  │   Values: []interface{}             // Associated values            │    │
│  │   Children: []int64                 // Child block IDs              │    │
│  │   Parent: int64                     // Parent block ID              │    │
│  │   NextLeaf: int64                   // Next leaf (for iteration)    │    │
│  │   PrevLeaf: int64                   // Previous leaf (bidirectional)│    │
│  │ }                                                                   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Iterator Types and Methods:                                                │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ Full Iterator:    ──────▶ [a,c,f,h,i,k,m,p,r,t,v,x,z]              │    │
│  │                   ◀──────                                          │    │
│  │                                                                     │    │
│  │ Range Iterator:   ──────▶ [f,h,i,k,m,p] (f ≤ key < r)              │    │
│  │                   ◀──────                                          │    │
│  │                                                                     │    │
│  │ Prefix Iterator:  ──────▶ [ka,kb,kc,kd] (prefix="k")               │    │
│  │                   ◀──────                                          │    │
│  │                                                                     │    │
│  │ Iterator Methods:                                                   │    │
│  │ • Next() bool                     // Move forward, return success   │    │
│  │ • Prev() bool                     // Move backward, return success  │    │
│  │ • Valid() bool                    // Check if positioned at valid   │    │
│  │ • Key() []byte                    // Get current key                │    │
│  │ • Value() interface{}             // Get current value              │    │
│  │ • NextItem() ([]byte, interface{}, bool) // Get and advance         │    │
│  │ • Peek() ([]byte, interface{}, bool)     // Get without advancing   │    │
│  │ • Seek(key []byte) error          // Position at specific key       │    │
│  │ • SeekToFirst() error             // Go to first key                │    │
│  │ • SeekToLast() error              // Go to last key                 │    │
│  │ • SetDirection(ascending bool)    // Change iteration direction     │    │
│  │ • HasNext() bool                  // Check if more items available  │    │
│  │ • BTree() *BTree                  // Get associated BTree           │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Insert Algorithm (Immutable - Copy-on-Write):                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ 1. Find leaf position for new key                                   │    │
│  │ 2. If leaf has space: create new leaf with inserted key             │    │
│  │ 3. If leaf is full: split into two leaves                           │    │
│  │ 4. Propagate changes up the tree (create new internal nodes)        │    │
│  │ 5. Update root if necessary                                         │    │
│  │ 6. Update leaf link pointers for iteration                          │    │
│  │                                                                     │    │
│  │ Node Full Condition: len(keys) >= 2*order - 1                       │    │
│  │ Split Point: mid = order - 1                                        │    │
│  │                                                                     │    │
│  │ Leaf Split Example (Order=4, MaxKeys=7):                            │    │
│  │ Full Leaf: [a,b,c,d,e,f,g] → Split at mid=3:                        │    │
│  │ Left: [a,b,c,d] (keeps mid key) Right: [e,f,g]                      │    │
│  │ Middle key 'd' stays in left leaf for leaf nodes                    │    │
│  │                                                                     │    │
│  │ Internal Split Example (Order=4, MaxKeys=7):                        │    │
│  │ Full Internal: [a,b,c,d,e,f,g] → Split at mid=3:                    │    │
│  │ Left: [a,b,c] Right: [e,f,g] Middle key 'd' promoted to parent      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Bidirectional Iteration:                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ Forward:  Leaf Block 2 ──next──▶ Leaf Block 3 ──next──▶ Block 4   │    │
│  │ Backward: Leaf Block 2 ◀──prev── Leaf Block 3 ◀──prev── Block 4   │    │
│  │                                                                     │    │
│  │ Iterator State Machine:                                             │    │
│  │ ┌─────────┐  Next/Prev  ┌─────────┐  Next/Prev  ┌─────────┐         │    │
│  │ │ Block 2 │ ─────────▶ │ Block 3 │ ─────────▶ │ Block 4 │         │    │
│  │ │ idx: 0  │ ◀───────── │ idx: 0  │ ◀───────── │ idx: 0  │         │    │
│  │ └─────────┘             └─────────┘             └─────────┘         │    │
│  │                                                                     │    │
│  │ Direction Control:                                                  │    │
│  │ • SetDirection(true): ascending=true, use nextAscending()           │    │
│  │ • SetDirection(false): ascending=false, use nextDescending()        │    │
│  │ • Prev(): Always moves backward regardless of direction flag        │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Metadata Storage:                                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ struct Metadata {                                                   │    │
│  │   RootBlockID: int64       // Current root location                 │    │
│  │   Order: int               // Tree order (min degree)               │    │
│  │   Extra: interface{}       // Custom metadata (e.g., SSTable info)  │    │
│  │ }                                                                   │    │
│  │                                                                     │    │
│  │ Storage: Reserved Block 2, BSON serialized                          │    │
│  │ const ReservedMetadataBlockID = 2                                   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Block ID Management:                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ New Node Creation:                                                  │    │
│  │ ┌───────────────────────────────────────────────────────────────┐   │    │
│  │ │ newNode := &Node{                                             │   │    │
│  │ │   BlockID: -1,        // Indicates new node                   │   │    │
│  │ │   IsLeaf: true,                                               │   │    │
│  │ │   // ... other fields                                         │   │    │
│  │ │ }                                                             │   │    │
│  │ │                                                               │   │    │
│  │ │ blockID, err := bt.storeNode(newNode)                         │   │    │
│  │ │ // Now newNode.BlockID = actual block ID                      │   │    │
│  │ └───────────────────────────────────────────────────────────────┘   │    │
│  │                                                                     │    │
│  │ Update Existing Node:                                               │    │
│  │ ┌───────────────────────────────────────────────────────────────┐   │    │
│  │ │ if node.BlockID != -1 && node.BlockID != 0 {                  │   │    │
│  │ │   blockID, err := bt.blockManager.Update(node.BlockID, data)  │   │    │
│  │ │ } else {                                                      │   │    │
│  │ │   blockID, err := bt.blockManager.Append(data)                │   │    │
│  │ │ }                                                             │   │    │
│  │ └───────────────────────────────────────────────────────────────┘   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Error Handling and Validation:                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ Invalid Block ID Handling:                                          │    │
│  │ ┌───────────────────────────────────────────────────────────────┐   │    │
│  │ │ if blockID == -1 {                                            │   │    │
│  │ │   return nil, errors.New("invalid block ID")                  │   │    │
│  │ │ }                                                             │   │    │
│  │ └───────────────────────────────────────────────────────────────┘   │    │
│  │                                                                     │    │
│  │ Order Validation:                                                   │    │
│  │ ┌───────────────────────────────────────────────────────────────┐   │    │
│  │ │ if order < 2 {                                                │   │    │
│  │ │   return nil, errors.New("order must be at least 2")          │   │    │
│  │ │ }                                                             │   │    │
│  │ │                                                               │   │    │
│  │ │ if bt.metadata.Order != order {                               │   │    │
│  │ │   return nil, fmt.Errorf("existing tree has order %d, "       │   │    │
│  │ │                         "requested %d", existing, requested)  │   │    │
│  │ │ }                                                             │   │    │
│  │ └───────────────────────────────────────────────────────────────┘   │    │
│  │                                                                     │    │
│  │ Root Verification:                                                  │    │
│  │ ┌───────────────────────────────────────────────────────────────┐   │    │
│  │ │ _, err = bt.loadNode(bt.metadata.RootBlockID)                 │   │    │
│  │ │ if err != nil {                                               │   │    │
│  │ │   return nil, fmt.Errorf("failed to load existing root: %v",  │   │    │
│  │ │                         err)                                  │   │    │
│  │ │ }                                                             │   │    │
│  │ └───────────────────────────────────────────────────────────────┘   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Core
- **Immutable design** Once written, BTrees are never modified, ensuring consistency
- **Configurable order** `SSTableBTreeOrder` controls node size and tree depth
- **Metadata storage** Supports arbitrary metadata attachment for SSTable information
- **Block-based storage** Integrates seamlessly with the block manager for efficient I/O

#### Advanced Features
- **Bidirectional iteration** Full support for forward and reverse traversal
- **Range queries** Efficient RangeIterator with start/end key bounds
- **Prefix iteration** Optimized PrefixIterator for prefix-based searches
- **Seek operations** Direct positioning to any key with `Seek`, `SeekToFirst`, `SeekToLast`
- **BSON serialization** Automatic serialization/deserialization of nodes and values

#### Iterator Capabilities
```go
// Multiple iterator types with consistent interface
iterator, err := btree.Iterator(ascending)                      // Full tree iteration
rangeIter, err := btree.RangeIterator(start, end, ascending)    // Range-bounded
prefixIter, err := btree.PrefixIterator(prefix, ascending)      // Prefix-based

// All iterators support
iter.Next()           // Advance in configured direction, returns bool
iter.Prev()           // Move opposite direction, returns bool  
iter.NextItem()       // Get current and advance: ([]byte, interface{}, bool)
iter.Peek()           // Get current without advancing: ([]byte, interface{}, bool)
iter.Seek(key)        // Position at specific key
iter.SetDirection()   // Change iteration direction
iter.Valid()          // Check if positioned at valid entry
iter.Key()            // Get current key: []byte
iter.Value()          // Get current value: interface{}
iter.HasNext()        // Check if more items available
```

#### Performance Optimizations
- **Lazy loading** Nodes loaded on-demand from block storage
- **Efficient splitting** Automatic node splitting maintains balance
- **Leaf linking** Direct leaf-to-leaf pointers for faster iteration
- **Memory efficient** Minimal memory footprint with block-based storage

#### Node Structure
- **Internal nodes** Store keys and child pointers for navigation
- **Leaf nodes** Store actual key-value pairs with next/prev links
- **BSON encoding** Consistent serialization format across all node types
- **Copy-on-write** New nodes created for modifications, originals preserved

#### Split Behavior
- **Node full condition** len(keys) >= 2*order - 1
- **Split point** mid = order - 1
- **Leaf splits** Middle key remains in left node (different from internal splits)
- **Internal splits** Middle key promoted to parent node
- **Link maintenance** NextLeaf/PrevLeaf pointers updated during leaf splits