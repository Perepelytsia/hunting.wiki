# usual loop
| duration, sec | iterations, op | max number, hunters | avg number, hunters |
| --- | --- | --- | --- |
| 28 | 66 | 2350407 | 552470 |

## golds 316 commit 5746b7d
* goos: linux
* goarch: amd64
* cpu: Intel(R) Core(TM) i5-10300H CPU @ 2.50GHz

| BenchmarkGetResult| op | ns/op | B/op | allocs/op |
| --- | --- | --- | --- | --- |
|8| 1 | 27920486565 | 85231220584  | 255243056  |

## golds 316 commit 1b6869f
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

| BenchmarkGetResult| op | ns/op | B/op | allocs/op |
| --- | --- | --- | --- | --- |
|8| 1 | 38820601541 | 96737191848  | 280821567  |