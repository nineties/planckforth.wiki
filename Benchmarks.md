# Environment

- Commit: [[4764a103abca22d9dc234a8bb53351a9c5dec0c8|https://github.com/nineties/planckforth/commit/4764a103abca22d9dc234a8bb53351a9c5dec0c8]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az231-71 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.227 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.341 |
| Python 3.8.10 | 297.584 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.365 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.646 |
| Python 3.8.10 | 587.395 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.335 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.633 |
| Python 3.8.10 | 615.853 |

