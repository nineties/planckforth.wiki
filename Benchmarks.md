# Environment

- Commit: [[c8e87b1dbfa5b5bbfaa02f303332937cc581c1a4|https://github.com/nineties/planckforth/commit/c8e87b1dbfa5b5bbfaa02f303332937cc581c1a4]]
- Intel(R) Xeon(R) CPU E5-2673 v3 @ 2.40GHz
- 6.78898 GB
- Linux fv-az190-980 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.168 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.284 |
| Python 3.8.10 | 143.994 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.302 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.531 |
| Python 3.8.10 | 293.265 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.289 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.579 |
| Python 3.8.10 | 292.737 |

