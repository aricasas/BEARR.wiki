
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

![](https://github.com/aricasas/BEARR/blob/main/img/put_rolling_avg_throughput.png)

![](https://github.com/aricasas/BEARR/blob/main/img/get_throughput.png)

In this experiment, we compare the put and get operations throughput as we vary the size ratio of the LSM tree. The data we get from the put operation throughput is really chaotic because compactions happen in some samples but not in others. To make the data easier to interpret and contrast, we calculated a running average of 5 samples, and this is what is displayed on the graph. The data from the get operations was left as is.

As we increase the size ratio of the LSM tree, we expect the put throughput to increase and the get throughput to decrease. We see that the put throughput increases. This shows that our database can be tuned to prioritize put operation throughput if the workload is write-heavy. But the get throughput seems to be pretty similar for all three size ratios. This indicates that we could increase the put throughput at a low cost to the get throughput (at least for these low size ratio values). This was not what we initially expected and we plan to perform more experiments measuring this in the future.

### Binary search vs. B-tree search

![](https://github.com/aricasas/BEARR/blob/main/img/get_0pct_throughput.png)

![](https://github.com/aricasas/BEARR/blob/main/img/get_50pct_throughput.png)

![](https://github.com/aricasas/BEARR/blob/main/img/get_100pct_throughput.png)

In this experiment, we compare the throughput of the get operation when using binary search vs. B-tree search when doing a point query to an SST. We also compare how enabling Monkey affects the get throughput. This is the only experiment where we disable Monkey on the database. We also test the performance of get operations where 0% are to keys that exist in the database, or 50% are to keys that exist, or 100% are to keys that exist. 

At 0% success for get operations, using Monkey is slightly faster since this test relies more on avoiding I/O from false positive filter queries. Binary search is last, but the difference isn't as big as in the other graphs. This is because there are fewer point queries to the SSTs, as it can skip them using the filters, so the binary search doesn't slow it down as much.

At 50% and 100% success for get operations, binary search is a lot slower than B-tree search. And everything is slower than at 0% success. In here, most get operations will result in I/O, so the binary search algorithm is a lot slower. As we can see from the spiky structure of the graphs, the throughput on gets is affected by how many and how big the SSTs are, but overall remains approximately constant as the database size grows. We didn't find much difference in performance whether we use Monkey or not. We expect that if the database size were to grow much more, then we would start seeing the positive effects more clearly.

### Concurrency

![](https://github.com/aricasas/BEARR/blob/main/img/get_concurrent_throughput.png)

![](https://github.com/aricasas/BEARR/blob/main/img/scan_concurrent_throughput.png)


In this experiment, we measure the throughput of concurrent reads from multiple threads. As we increase the number of threads, we can perform many concurrent file reads to the SSTs. Since this experiment is running on the teach.cs server, which uses SSDs for storage, we expect the throughput to increase. This is because SSDs can perform I/Os in parallel. However, there seems to be a point of diminishing returns, where adding more threads cannot increase throughput past this. 

### Full database scan

![](https://github.com/aricasas/BEARR/blob/main/img/full_scan_throughput.png)

In this experiment, we measure the throughput of doing a full database scan as the database grows. Before the database grows to 256 MiB, the whole database can fit in the buffer pool, so the throughput has really high peaks when it has cached the SSTs and reads from memory. After 256 MiB, the throughput settles at ~100 MiB/sec.