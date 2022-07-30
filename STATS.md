# usual loop
| duration, sec | iterations, op | max number, hunters | avg number, hunters |
| --- | --- | --- | --- |
| 28 | 66 | 2350407 | 552470 |

## golds 316 commit 5746b7d
* goos: linux
* goarch: amd64
* cpu: Intel(R) Core(TM) i5-10300H CPU @ 2.50GHz

| BenchmarkGetResult| op | s/op | GB/op | mln allocs/op |
| --- | --- | --- | --- | --- |
|8| 1 | 28 | 85  | 255 |

## golds 316 commit ada3c4a
| interval, sec | Alloc, GiB | TotalAlloc, GiB | Sys, GiB | NumGC |
| --- | --- | --- | --- | --- |
| 21 | 4 | 50 | 7 | 77 |
| last | 0 | 79 | 7 | 105 |

## golds 316 commit a26b821
| (*hunter).addPath | (*manager).iteration | (*manager).cloneHunters | (*manager).proccess |
| --- | --- | --- | --- |
| 2989.01 MB | 195.01 MB | 41.51 MB | 0 MB |

## commit d07b8b4
signal: killed

# usual loop + optimization 1
| duration, sec | iterations, op | max number, hunters | avg number, hunters |
| --- | --- | --- | --- |
| 35 | 36463051 | 32 | 18 |

## golds 316 commit 5746b7d
* goos: linux
* goarch: amd64
* cpu: Intel(R) Core(TM) i5-10300H CPU @ 2.50GHz

| BenchmarkGetResult| op | s/op | GB/op | mln allocs/op |
| --- | --- | --- | --- | --- |
|8| 1 | 39 | 97  | 281  |

## golds 316 commit 3f8baa3
| interval, sec | Alloc, MiB | TotalAlloc, GiB | Sys, MiB | NumGC |
| --- | --- | --- | --- | --- |
| 15 | 3 | 34 | 13 | 9731 |
| last | 0 | 90 | 13 | 25362 |

## golds 316 commit 73fefd8
| runtime.allocm | runtime.malg | runtime.acquireSudog | runtime.gcBgMarkWorker |
| --- | --- | --- | --- |
| 2050 kB | 512.20 kB | 512.20 kB | 512.20 kB |