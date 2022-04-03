Date: 2022-04-04
```
Kernel: Darwin Kernel Version 21.3.0
Go: 1.17
CPU: Apple M1
Memory: 16G

$ go test -benchmem -run=^$ -bench ^BenchmarkDB
goos: darwin
goarch: arm64
pkg: github.com/millken/archivedb
BenchmarkDB_Put/128BSync-8                 25969             49414 ns/op           2.59 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/256BSync-8                 23349             58590 ns/op           4.37 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/1KSync-8                   16059            108691 ns/op           9.42 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/2KSync-8                    8773            125873 ns/op          16.27 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/4KSync-8                    8341            164573 ns/op          24.89 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/8KSync-8                    5816            253743 ns/op          32.28 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/16KSync-8                   3864            346818 ns/op          47.24 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/32KSync-8                   2908            462872 ns/op          70.79 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/128BNoSync-8             6662833               181.0 ns/op       707.16 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/256BNoSync-8             4567159               276.0 ns/op       927.51 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/1KNoSync-8               2141401               577.0 ns/op      1774.77 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/2KNoSync-8               1000000              1079 ns/op        1898.59 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/4KNoSync-8                534291              2543 ns/op        1610.70 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/8KNoSync-8                199545              7121 ns/op        1150.42 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/16KNoSync-8               120132             11255 ns/op        1455.75 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Put/32KNoSync-8                39198             32547 ns/op        1006.78 MB/s          16 B/op          1 allocs/op
BenchmarkDB_Get/128B-8                  15579483                76.64 ns/op     1670.05 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Get/256B-8                  13469902                88.59 ns/op     2889.59 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Get/512B-8                  10036357               118.6 ns/op      4318.57 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Get/1K-8                     5773765               207.1 ns/op      4944.79 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Get/2K-8                     3448724               349.3 ns/op      5863.70 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Get/4K-8                     1841253               655.2 ns/op      6251.95 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Get/8K-8                      920562              1248 ns/op        6564.82 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Get/16K-8                     481984              2433 ns/op        6734.60 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Get/32K-8                     253700              4731 ns/op        6926.12 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Delete-8                     7906467               153.6 ns/op            16 B/op          1 allocs/op
PASS
ok      github.com/millken/archivedb    41.039s
$ ./go-kv-benchmark -d .  -e archivedb -n 10000000; rm -rf bench_* 
Number of keys: 10000000
Minimum key size: 16, maximum key size: 64
Minimum value size: 128, maximum value size: 512
Concurrency: 1
Running archivedb benchmark...
Put: 6.517 sec, 1534421 ops/sec
Get: 251.810 sec, 39712 ops/sec
Put + Get time: 258.328 sec
File size: 4.13GB
MemoryStats: Alloc = 976 MiB    TotalAlloc = 3337 MiB   Sys = 2525 MiB  NumGC = 9
```