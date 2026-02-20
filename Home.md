# BEARR - Better Efficient Alternative to RocksDB in Rust
<p align="center">
  <img src="https://github.com/aricasas/BEARR/blob/main/img/bearr.png" width="500" />
</p>

BEARR is a high-performance, multithread key-value engine written in Rust.

## Status

All core features are complete.

The following bonus features have also been implemented:
- Handling sequential flooding (with 2Q algorithm)
- Dostoevsky
- Using a min-heap for Dostoevsky
- Monkey

We also have the following additional features:
- Support for concurrent gets and scans from several threads
- Write Ahead Logging

The public interface is fully tested, and most internal interfaces also have dedicated unit tests. More info in the "Tests" section of the README.

We have a set of 25 benchmarks that are used to measure and compare database throughput as we vary our configuration parameters.

## How to run

### Tests
You can view the latest test results in GitHub Actions via our workflow and the time each test takes, plus the maximum memory usage of all tests. 
#### Docker 
To run across all platforms, you can use **docker** to run the project. 
```bash
git clone https://github.com/aricasas/BEARR.git
cd BEARR 
docker build -f bearr-test .
docker run bearr-test
```

### In Rust

If you have [Rust and Cargo installed](https://rust-lang.org/tools/install/), you can use Cargo to run tests and experiments.

The basic command is `cargo test` to run all tests in debug mode. To run in release mode, use the `--release` flag. To run while capturing `println` output, provide `-- --nocapture` to the command. To run a specific test or set of tests, provide the name as an argument.

There are three conditional compilation options in the form of Cargo features:
- `binary_search`: use binary search instead of B-tree search for SSTs.
- `uniform_bits`: assign the same number of bits per entry for each LSM level instead of using Monkey.
- `keep_test_files`: do not delete any test files created as a result of running tests.

As an example, to run all the tests in `database.rs` in release mode with `binary_search` and `keep_test_files` active, run the command:

```
cargo test --release database --features binary_search,keep_test_files
```

To run the `test_concurrency` test in `database.rs` with `uniform_bits` active and `println` output visible, run the command:

```
cargo test database::tests::test_concurrency --features uniform_bits -- --nocapture
```

## Interface

Our project is designed as a library. The main item of interest is the `Database` struct.

Note that this project is Linux-exclusive.

`Database::create(name, configuration)` - creates and returns a database at the given path with the given configuration. Configuration options (`DbConfiguration`) include:
- Options for the LSM tree (`LsmConfiguration`):
  - Size ratio
  - Memtable capacity
  - Number of bits for the bloom filter
- Buffer pool capacity
- Number of pages to buffer for file writes
- Number of pages to buffer for sequential file reads
- Number of operations to buffer for the write-ahead log

`Database::open(name)` - opens and returns an existing database located at the given path.

`database.get(key)` - Returns the value for the given key.

`database.put(key, value)` - inserts the given key-value pair into the database.

`database.delete(key)` - deletes the key-value pair with the given key from the database.

`database.scan(start..=end)` - returns an iterator of key-value pairs where the key is in the given range (start to end inclusive).

`database.flush()` - manually flushes the database, writing the memtable to an SST and writing LSM metadata to disk. The database automatically handles closing upon being dropped, but this function can optionally be called if you need to handle any errors arising from the closing process.

For more details on the interface, run `cargo doc --open`, or see `examples/example.rs` for example usage. You can run the example with `cargo run --example example`.

## Tests

For the public interface, all major documented details were tested. `database.rs` has some basic unit tests (`test_basic`, `test_persistence`, `test_errors`) as well as two larger tests that involve performing a large number of random operations and comparing the results against a `HashMap` oracle: `test_chaotic`, which is single-threaded and intermixes database read (get and scan) and write (put, delete, flush, and close & reopen) operations, and `test_concurrency`, which is multi-threaded and only involves read operations.

For internal interfaces, we tested everything that we felt needed testing. For interfaces that were a thin wrapper around another interface (e.g. database and LSM tree, SST and B-tree), we let the wrapped interface be tested indirectly via the wrapper interface. Most checks involved are automated, but some tests have output that can be inspected to verify correctness even further.

## Experiments

We designed several experiments to measure the throughput of our get, put, and scan operations. Unless otherwise specified, these were run on the teach.cs server with the following parameters:

- Memtable capacity: 10 MiB
- Buffer pool capacity: 256 MiB
- Bloom filter bits per entry at L1 (using Monkey): 13 bits
- LSM tree size ratio: 4
- Compaction write buffering: 96 pages
- Sequential readahead buffering: 128 pages
- Write-ahead log: disabled
- Final database size: 1 GiB
- One sample every 16 MiB of data inserted

We picked the memtable capacity to match what was requested. We picked 256 MiB as the buffer pool capacity to be able to see the difference in our throughputs as the database grows too big to fit in the buffer pool. Our database uses Monkey by default to allocate memory to bloom filters, and we calculated that the total memory used in a 1 GiB database with 8 bits per entry is 512 MiB. To match this total amount of memory, we use 13 bits per entry at the highest LSM tree level, and with Monkey, this will end up using a similar amount of total memory. We calculated this in `bloom_bits.py`. We use a size ratio of 4, as we saw this gives us a good balance between read and write throughputs. We chose 96 pages for read buffering and 128 pages for write buffering after a little testing on the teach.cs server showed they provided reasonable performance. We disable the write-ahead logging feature since its performance is really slow for now.


To run all the experiments and get the CSV data output used to generate the figures, use:
```sh
$ ./run_experiments.sh
```

This will run 25 benchmarks that build a 1 GiB database each and take a sample of the throughput every 16 MiB. The shortest takes around 4 min and the longest around 30 min. In total, they took 3 hours on the teach.cs server. Note that the units used in the output files are in terms of key-value pairs and not MiB like the graphs. [Here](https://colab.research.google.com/drive/12Wkc125rhlBuqOs8nubJG3m1yyit6w_Y?usp=sharing) is the Google Colab file we use to generate the graphs from the CSV files.

To run a specific benchmark, we can use:
```sh
$ cargo build --release
$ ./target/release/experiments --<benchmark_name> out.csv [OPTIONS]
```

To help see the configuration options available and possible benchmarks, use:
```sh
$ cargo build --release
$ ./target/release/experiments --help
```

And there are plenty of example usages in the `run_experiments.sh` file.

All the experiments insert unique uniformly random keys and values, and queries are also uniformly randomly distributed.

### LSM tree size ratio

![](img/put_rolling_avg_throughput.png)

![](img/get_throughput.png)

In this experiment, we compare the put and get operations throughput as we vary the size ratio of the LSM tree. The data we get from the put operation throughput is really chaotic because compactions happen in some samples but not in others. To make the data easier to interpret and contrast, we calculated a running average of 5 samples, and this is what is displayed on the graph. The data from the get operations was left as is.

As we increase the size ratio of the LSM tree, we expect the put throughput to increase and the get throughput to decrease. We see that the put throughput increases. This shows that our database can be tuned to prioritize put operation throughput if the workload is write-heavy. But the get throughput seems to be pretty similar for all three size ratios. This indicates that we could increase the put throughput at a low cost to the get throughput (at least for these low size ratio values). This was not what we initially expected and we plan to perform more experiments measuring this in the future.

### Binary search vs. B-tree search

![](img/get_0pct_throughput.png)

![](img/get_50pct_throughput.png)

![](img/get_100pct_throughput.png)

In this experiment, we compare the throughput of the get operation when using binary search vs. B-tree search when doing a point query to an SST. We also compare how enabling Monkey affects the get throughput. This is the only experiment where we disable Monkey on the database. We also test the performance of get operations where 0% are to keys that exist in the database, or 50% are to keys that exist, or 100% are to keys that exist. 

At 0% success for get operations, using Monkey is slightly faster since this test relies more on avoiding I/O from false positive filter queries. Binary search is last, but the difference isn't as big as in the other graphs. This is because there are fewer point queries to the SSTs, as it can skip them using the filters, so the binary search doesn't slow it down as much.

At 50% and 100% success for get operations, binary search is a lot slower than B-tree search. And everything is slower than at 0% success. In here, most get operations will result in I/O, so the binary search algorithm is a lot slower. As we can see from the spiky structure of the graphs, the throughput on gets is affected by how many and how big the SSTs are, but overall remains approximately constant as the database size grows. We didn't find much difference in performance whether we use Monkey or not. We expect that if the database size were to grow much more, then we would start seeing the positive effects more clearly.

### Concurrency

![](img/get_concurrent_throughput.png)

![](img/scan_concurrent_throughput.png)


In this experiment, we measure the throughput of concurrent reads from multiple threads. As we increase the number of threads, we can perform many concurrent file reads to the SSTs. Since this experiment is running on the teach.cs server, which uses SSDs for storage, we expect the throughput to increase. This is because SSDs can perform I/Os in parallel. However, there seems to be a point of diminishing returns, where adding more threads cannot increase throughput past this. 

### Full database scan

![](img/full_scan_throughput.png)

In this experiment, we measure the throughput of doing a full database scan as the database grows. Before the database grows to 256 MiB, the whole database can fit in the buffer pool, so the throughput has really high peaks when it has cached the SSTs and reads from memory. After 256 MiB, the throughput settles at ~100 MiB/sec.

## Working process

This library was created by Ari, Bonan, and Hooman as a group programming project for the CSC443 Database System Technology course at U of T. We used a combination of asynchronous collaboration via Discord and synchronous collaboration via weekly meetings.

Our synchronous work led to a somewhat unusual Git workflow that relied on heavy communication to coordinate pushes and resolve merge conflicts. Note that our Git history is not necessarily the most reliable way to assess how we divided our work, given the workflow for merging branches and the non-visible work we all contributed.

## Contributing

We welcome contributions to BEARR! Whether you're fixing bugs, adding features, improving documentation, or sharing ideas, your help is appreciated.

### How You Can Contribute

- **Code contributions**: Implement new features, optimize performance, or fix bugs
- **Documentation**: Improve explanations, add examples, or fix typos
- **Testing**: Write additional tests or report issues you discover
- **Ideas**: Suggest new features or improvements through GitHub Issues
- **Experiments**: Run benchmarks and share your results

### Getting Started

1. Fork the repository
2. Create a new branch for your feature (`git checkout -b feature/amazing-feature`)
3. Make your changes and ensure tests pass (`cargo test` -- make sure to also test with `--features binary_search` and `--features uniform_bits`)
4. Commit your changes (`git commit -m 'Add amazing feature'`)
5. Push to your branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

### Development Guidelines

- Follow Rust's standard formatting (use `cargo fmt`)
- Run `cargo clippy` to catch common issues
- Add tests for new functionality
- Update documentation as needed
- Keep commits focused and write clear commit messages

### Questions or Need Help?

Feel free to open an issue if you have questions or need guidance. We're happy to help new contributors get started!

---

We'd love to grow this project with your help. Every contribution, no matter how small, makes a difference! 🐻

## Todos
- Async Writes with io_uring
- Binary writes to the WAL
- Partial compactions