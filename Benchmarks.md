# Environment

- Commit: [[f7cd936d79a7895bd60e73c6283efd031fb5817e|https://github.com/nineties/planckforth/commit/f7cd936d79a7895bd60e73c6283efd031fb5817e]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az193-83 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.195 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.341 |
| Python 3.8.10 | 175.670 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.402 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.635 |
| Python 3.8.10 | 350.270 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.334 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.664 |
| Python 3.8.10 | 344.649 |

