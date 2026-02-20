
## Design

```mermaid
```

### Public interface

The KV-store APIs are implemented on the `Database` struct in `database.rs`.

Keys and values are of the `u64` type (64-bit unsigned integer). The tombstone value for deletions is represented as `u64::MAX`, and trying to insert this value into the database will return an error.

### LSM tree


LSM trees are implemented as the `LsmTree` struct in `lsm.rs`. They make use of Dostoevsky for compaction, and Monkey (optional, enabled by default) for assigning bloom filter bits.

#### Memtable

Our memtable is implemented as a Red-Black binary tree. The current implementation is the `MemTable<K, V>` struct in `memtable.rs`, which is generic over the types of keys and values. We only ever use it with the specific types of u64 for both keys and values, but we implemented it as generic in case we decided to change this in the future. The nodes in the tree store their keys, their values, their color, and pointers to their two children. We don't store pointers to the parents, and we use a non-recursive, top-down, one-pass algorithm for insertion and updates, which was inspired by [this source](https://web.archive.org/web/20190207151651/http://www.eternallyconfuzzled.com/tuts/datastructures/jsw_tut_rbtree.aspx). It also provides range scans via an iterator interface using a non-recursive algorithm.

The tree structure is stored in a contiguous vector of nodes, and we use indices into the vector as our pointers. This made the implementation process easier to write in safe Rust, and it allows us to very easily allocate the entire memory for the memtable up front and only once, when the database is opened.

#### Merging

Throughout our code, we use Rust iterators to handle sequences of key-value pairs to avoid the need to allocate and store all the data in memory. The memtable and the SSTs provide iterator interfaces, which we combine to perform compactions.

`MergedIterator` in `merge.rs` merges a list of such iterators into one large iterator, ensuring we preserve sorted order and that we only return the newest version of a given key-value pair. A min-heap is used in order to implement this merging iterator in an efficient way when there are more than two iterators being merged.

This merged iterator is also responsible for either preserving or erasing tombstone values as it reads them. When returning a scan iterator to the user, or when compacting at the last layer of the LSM tree, we pass in a flag to this merged iterator that makes it delete tombstone values from its output. 

### SST and B-tree

SSTs (Sorted String Tables) are immutable files that store key-value data on disk. Each SST consists of four main sections written in the following order:

**Metadata → Leafs → Nodes → Bloom Filter**

#### SST File Layout
```
┌─────────────────────────────────────────────────────────────┐
│ Page 0: METADATA                                            │
│  - Magic number, offsets, tree depth, sizes                 │
├─────────────────────────────────────────────────────────────┤
│ Pages 1..nodes_offset: LEAF NODES                           │
│  - Sorted key-value pairs (actual data)                     │
│  - Each leaf contains up to KEYS_PER_NODE pairs             │
├─────────────────────────────────────────────────────────────┤
│ Pages nodes_offset..bloom_offset: INTERNAL NODES            │
│  - Tree structure for navigation                            │
│  - Each node contains (largest_key, page offset) pairs      │
│  - Bottom internal nodes point to leaf pages offset         │
│  - Upper nodes point to lower internal nodes                │
├─────────────────────────────────────────────────────────────┤
│ Pages bloom_offset..end: BLOOM FILTER                       │
│  - Bitmap                                                   │
│  - Hash functions                                           │
└─────────────────────────────────────────────────────────────┘
```


---

#### Metadata
The metadata section stores critical information about the SST, including:
- Offsets for each section (leafs, nodes, bloom filter)
- Total SST size
- Bloom filter size and number of hash functions

---

#### Leafs
Leafs are sorted blocks of key-value pairs stored contiguously on disk in the format of Pages. They can be viewed as a persistent, sorted representation of the memtable. Each leaf contains up to 255 key-value pairs (approximately `PAGE_SIZE / (KEY_SIZE + VALUE_SIZE)` = `4096B / 16B` ≈ 255 entries per page).

---

#### Nodes (B+ Tree Index)
The nodes form a B+ tree index over the leafs, enabling efficient lookups. 

**Structure:**
- Each node can reference up to 255 children
- Internal nodes store the maximum key from each child
- The lowest level of nodes points directly to leaf pages
- Nodes are written contiguously to maintain good read/write locality

**Performance Analysis:**

For a 10GB database:
- **Tree depth:** $\log_{255}(\frac{10 \times 10^9}{16}) \approx 4$
- **Index size:** $\frac{10^{10}}{16 \times 255 \times 255} \times 4096 \approx 40\text{MB}$
- **Overhead:** 40MB / 10GB = **0.4%** (negligible)

**Lookup Performance:**
- **With B-tree:** `Tree Depth + 1` I/O accesses (~5 I/Os for 10GB)
- **Without B-tree (binary search):** $\log_2(\frac{\text{DataSize}}{16 \times 255})$ I/O accesses (~21 I/Os for 10GB)

The B-tree index provides approximately **5× faster lookups** compared to binary search. You can disable indexing and use binary search with the `--features binary_search` flag.

**Trade-off:** The B-tree requires sufficient memory to construct the index during SST creation but not more is needed after the construction phase.

---

#### Bloom Filter
Each SST includes a Bloom filter to quickly determine if a key might exist in the file without reading the entire SST.

**Implementation:**
- Stored as a contiguous byte array after the nodes section
- Size and hash function count are configurable
- Optimizations like Monkey are applied for efficiency

---

#### SST Consistency Guarantees
SSTs maintain consistency through a write-ordering protocol:

**Write Order:** Leafs → Nodes → Bloom Filter → Metadata

The metadata contains a magic number that serves as a consistency check. If any error occurs during the write process, the magic number will be invalid, marking the SST as corrupt and preventing its use. This ensures that partially written SSTs are never treated as valid.

### File system and buffer pool

We have a `FileSystem` struct, implemented in `file_system.rs`, for working with data files. Page IDs -- data of the form (LSM level, SST number, page number) -- are translated into file names by the file system to access files.

The buffer pool, implemented as a hash table, is part of the file system. In order to share the file system in multiple places while simultaneously mutating the buffer pool, we have an inner file system behind a mutex.

Modifying a file invalidates its entries in the buffer pool. To help with this, we have a different page ID type for the buffer pool. Translating between the two ID types is done by the `FileMap` struct, which can disassociate a buffer pool page ID from a regular page ID when the entries in the buffer pool are invalidated.

#### Hashing and hash table

The hash table is implemented in `hashtable.rs` as the `HashTable` struct. It uses linear probing to resolve collisions.

For hash functions, we have a common `HashFunction` struct in `hash.rs` that is used in both the hash table and the bloom filter. It is initialized with a random seed upon creation. The hash algorithm used is MurmurHash.

#### Eviction policy

We implemented the 2Q algorithm as our buffer pool eviciton policy. This algorithm is good for our use case since it can handle large sequential reads without losing track of all the hot pages. It works by having two queues, one FIFO queue for new pages, and one LRU queue for hot pages. Thus, a large sequential scan could flush all the pages in the FIFO queue, but the hot pages will remain untouched in the LRU queue. For more details on the 2Q algorithm, [here](https://www.vldb.org/conf/1994/P439.PDF) is the paper that introduced the algorithm.

In particular, we implement the full 2Q algorithm with parameters `Kin = 25%` and `Kout = 50%` as these were picked as good middle ground values in the paper.


### Write-Ahead Logging (WAL)

The database implements a configurable write-ahead logging system to ensure durability and crash recovery. 
In our implementation, each write operation follows a buffered logging protocol. When a key-value pair is inserted into the database via a `put` operation, the entry is first appended to an in-memory log buffer. This buffer accumulates write operations until it reaches a configurable threshold size, at which point all buffered entries are synchronously flushed to the persistent log file on disk using an `fsync` operation to ensure durability. This batching strategy amortizes the cost of expensive disk synchronization operations across multiple writes, improving overall write throughput.

During database initialization or recovery, the system performs a sanity check operation by replaying the entire log file. This process reconstructs the in-memory state by applying all logged operations sequentially, ensuring that the database reflects all committed writes that were persisted to the log but may not have been flushed to the SST files before a crash. The redo mechanism is critical for maintaining consistency and preventing data loss across restart boundaries.

To prevent unbounded log file growth, the system implements a checkpointing mechanism. When the memtable is flushed to disk as an SST file, the corresponding entries in the log file become redundant since they are now durably stored in the persistent SST structure. At this point, the log file is truncated, removing all entries that have been successfully persisted to SSTs. This checkpointing process keeps the log file size manageable and reduces recovery time, as fewer log entries need to be replayed during startup.

The log buffer size is a tuning parameter that presents a fundamental tradeoff between robustness and performance. Smaller buffer sizes result in more frequent synchronous flushes to disk, which increases the I/O overhead and reduces write throughput. However, this configuration provides stronger durability guarantees since less data resides in volatile memory at any given time. Conversely, larger buffer sizes improve performance by reducing the frequency of expensive disk synchronization operations and allowing more effective batching of writes. The drawback is that more data may be lost if a crash occurs before the buffer is flushed, as all uncommitted entries in the buffer will be lost.

To quantify this tradeoff, we introduce a **Robustness Metric** defined as:

$$\text{Robustness Metric} = \frac{\text{Log Buffer Size}}{\text{Memtable Size}}$$

This metric represents the upper bound of the expected fraction of data loss relative to the total in-memory state in the event of a system crash. For example, a robustness metric of 0.1 indicates that at most, 10% of the memtable's data could be lost in a worst-case crash scenario where the log buffer has not yet been flushed. A lower metric indicates a more robust configuration with smaller potential data loss windows, while a higher metric suggests prioritization of performance over durability. You can tune this parameter based on your application's specific requirements.

** Disclaimer: As of now, because of the format of the WAL and since it's a text file, the performance is not good. But it works, and there are several tests simulating a database crash and showing how the recovery works. For future work, the text file can be converted to a binary file for optimized operations.
