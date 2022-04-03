Kernel: 5.10.0-11-amd64
Go: 1.18
CPU: AMD Ryzen 7 4800H with Radeon Graphics (16) @
Memory: 6457MiB / 30076MiB
```
$ go test -benchmem -run=^$ -bench ^BenchmarkDB  
goos: linux
goarch: amd64
pkg: github.com/millken/archivedb
cpu: AMD Ryzen 7 4800H with Radeon Graphics         
BenchmarkDB_Put/128BNoSync-16            2512318               452.8 ns/op       282.70 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/256BNoSync-16            1809276               724.1 ns/op       353.56 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/1KNoSync-16              1000000              1847 ns/op         554.54 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/2KNoSync-16               392989              3314 ns/op         617.92 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/4KNoSync-16               215373              6626 ns/op         618.16 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/8KNoSync-16               141897             11190 ns/op         732.10 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/16KNoSync-16               45627             22331 ns/op         733.70 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/32KNoSync-16               35617             48176 ns/op         680.17 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/128BSync-16                 1119           1024888 ns/op           0.12 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/256BSync-16                 1080           1025090 ns/op           0.25 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/1KSync-16                   1113           1060144 ns/op           0.97 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/2KSync-16                   1176           1075067 ns/op           1.90 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/4KSync-16                   1100           1107314 ns/op           3.70 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/8KSync-16                   1119           1168157 ns/op           7.01 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/16KSync-16                   954           1108564 ns/op          14.78 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Put/32KSync-16                   982           1136565 ns/op          28.83 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Get/128B-16                 14098174                83.09 ns/op     1540.41 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Get/256B-16                 13593679                90.79 ns/op     2819.56 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Get/512B-16                 11241572               110.4 ns/op      4636.84 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Get/1K-16                    7166984               142.7 ns/op      7174.52 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Get/2K-16                    6038882               207.5 ns/op      9868.85 MB/s           0 B/op          0 allocs/op
BenchmarkDB_Get/4K-16                    3814165               279.6 ns/op      14648.85 MB/s          0 B/op          0 allocs/op
BenchmarkDB_Get/8K-16                    2637242               467.6 ns/op      17518.10 MB/s          0 B/op          0 allocs/op
BenchmarkDB_Get/16K-16                   1445710               865.1 ns/op      18938.35 MB/s          0 B/op          0 allocs/op
BenchmarkDB_Get/32K-16                    715684              1678 ns/op        19523.41 MB/s          0 B/op          0 allocs/op
BenchmarkDB_Delete-16                    5485443               267.9 ns/op             0 B/op          0 allocs/op
PASS
ok      github.com/millken/archivedb    44.094s
$ ./go-kv-benchmark -d . -e archivedb -n 10000000;rm -rf bench_*
Number of keys: 10000000
Minimum key size: 16, maximum key size: 64
Minimum value size: 128, maximum value size: 512
Concurrency: 1
Running archivedb benchmark...
Put: 12.987 sec, 769995 ops/sec
Get: 6.504 sec, 1537543 ops/sec
Put + Get time: 19.491 sec
File size: 4.13GB
MemoryStats: Alloc = 976 MiB    TotalAlloc = 3185 MiB   Sys = 2482 MiB  NumGC = 8
```