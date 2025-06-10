Wildcat uses a lock-free LRU cache for block manager handles.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Lock-Free LRU Cache                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Node Structure:                                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ struct Node {                                                       │    │
│  │   key: interface{}                                                  │    │
│  │   value: *ValueWrapper  (atomic pointer)                            │    │
│  │   accessCnt: uint64     (atomic counter)                            │    │
│  │   timestamp: int64      (nanosecond precision)                      │    │
│  │   next: *Node          (atomic pointer)                             │    │
│  │   prev: *Node          (atomic pointer)                             │    │
│  │   onEvict: EvictionCallback                                         │    │
│  │   markedForEviction: int32  (atomic flag)                           │    │
│  │ }                                                                   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Cache Layout:                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                        Doubly Linked List                           │    │
│  │                                                                     │    │
│  │ ┌─────────┐      ┌─────────┐      ┌─────────┐      ┌─────────┐      │    │
│  │ │Sentinel │◀──▶│ Node A  │◀──▶│ Node B  │◀──▶│ Node C  │      │    │
│  │ │(Header) │      │Access:15│      │Access:8 │      │Access:3 │      │    │
│  │ └─────────┘      └─────────┘      └─────────┘      └─────────┘      │    │
│  │      ▲                                                    ▲         │    │
│  │      │                                                    │         │    │
│  │   head (atomic)                                      tail (atomic)  │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Eviction Algorithm:                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ Score = accessWeight * accessCount + timeWeight * age               │    │
│  │                                                                     │    │
│  │ Default: accessWeight = 0.8, timeWeight = 0.2                       │    │
│  │                                                                     │    │
│  │ Eviction Triggers:                                                  │    │
│  │ • Load factor >= 95% (capacity * 0.95)                              │    │
│  │ • Emergency: Load factor >= 100%                                    │    │
│  │                                                                     │    │
│  │ Eviction Process:                                                   │    │
│  │ 1. Mark nodes for eviction (atomic CAS)                             │    │
│  │ 2. Enqueue to eviction queue                                        │    │
│  │ 3. Background processing removes from list                          │    │
│  │ 4. Call eviction callbacks                                          │    │
│  │ 5. Reuse nodes for new entries                                      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Anti-Thrashing Mechanisms:                                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ • Lazy Eviction: Only evict when near capacity                      │    │
│  │ • Smart Scoring: Balance access frequency vs age                    │    │
│  │ • Node Reuse: Recycle evicted nodes for new entries                 │    │
│  │ • Progress Tracking: Detect and recover from stuck states           │    │
│  │ • Emergency Recovery: Repair corrupted pointers                     │    │
│  │                                                                     │    │
│  │ Stuck State Detection:                                              │    │
│  │ if (now - lastProgress > 10ms && stuckCounter > 5) {                │    │
│  │   emergencyRecovery();  // Clear queues, repair pointers            │    │
│  │ }                                                                   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  Concurrent Operations:                                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ Thread 1: Get("key1")           Thread 2: Put("key2", val)          │    │
│  │     │                                 │                             │    │
│  │     ▼                                 ▼                             │    │
│  │ Lock-free traversal             Atomic tail append                  │    │
│  │ Atomic access count++           CAS retry with backoff              │    │
│  │ No blocking                     Automatic tail repair               │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Advanced Features
- **Lock-free design** Atomic operations with lazy eviction
- **Anti-thrashing** Smart eviction with access pattern analysis
- **Load factor awareness** Only evicts when near capacity (95%+)
- **Emergency recovery** Automatic detection and recovery from stuck states
- **Node reuse** Efficient memory management with node recycling

#### Eviction Algorithm
```bash
evictionScore = accessWeight * accessCount + timeWeight * age
```
- **Balanced approach** Considers both access frequency and recency
- **Configurable weights** `BlockManagerLRUAccesWeight` controls the balance
- **Gradual eviction** Evicts `BlockManagerLRUEvictRatio` portion when needed
- **Emergency fallback** Aggressive cleanup when cache becomes unresponsive

#### Performance Optimizations
- **Batched processing** Processes eviction queue in controlled batches
- **Progress tracking** Monitors cache operations to detect performance issues
- **Concurrent-safe** Multiple threads can safely access cached resources
- **Resource cleanup** Automatic resource management with eviction callbacks
