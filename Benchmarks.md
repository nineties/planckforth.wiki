# Environment

- Commit: #c2dab6d2202680b54f7e93f71be9f88c8cdf895d
- Intel(R) Xeon(R) CPU E5-2673 v3 @ 2.40GHz
- 6.79134 GB
- Linux fv-az278-574 5.4.0-1046-azure #48-Ubuntu SMP Tue Apr 13 07:18:42 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.176 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.309 |
| Python 3.8.5 | 148.867 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.321 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.577 |
| Python 3.8.5 | 307.906 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.354 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.581 |
| Python 3.8.5 | 295.449 |

