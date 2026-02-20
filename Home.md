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