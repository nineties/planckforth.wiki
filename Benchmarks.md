# Environment

- Commit: [[003c9c2fa1c35b05fa6d5a2e22e0365b646dea9e|https://github.com/nineties/planckforth/commit/003c9c2fa1c35b05fa6d5a2e22e0365b646dea9e]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az190-768 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.243 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.342 |
| Python 3.8.10 | 185.577 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.373 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.657 |
| Python 3.8.10 | 376.623 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.347 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.666 |
| Python 3.8.10 | 359.416 |

