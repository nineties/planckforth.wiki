# Environment

- Commit: [[07c7c629fde3d7832bbe1efedf66ffb6d33c30a6|https://github.com/nineties/planckforth/commit/07c7c629fde3d7832bbe1efedf66ffb6d33c30a6]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az278-410 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.227 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.341 |
| Python 3.8.10 | 195.138 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.356 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.655 |
| Python 3.8.10 | 379.366 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.387 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.666 |
| Python 3.8.10 | 370.983 |

