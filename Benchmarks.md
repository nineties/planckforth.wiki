# Environment

- Commit: [[71bb8bcaaed1eba1b7679388b002d39c0e00ca34|https://github.com/nineties/planckforth/commit/71bb8bcaaed1eba1b7679388b002d39c0e00ca34]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az182-595 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.217 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.342 |
| Python 3.8.10 | 169.063 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.342 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.648 |
| Python 3.8.10 | 349.366 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.362 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.662 |
| Python 3.8.10 | 341.123 |

