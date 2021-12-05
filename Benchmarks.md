# Environment

- Commit: [[a54400e3c4351093ece49f103c7dd5ff6cbf65cc|https://github.com/nineties/planckforth/commit/a54400e3c4351093ece49f103c7dd5ff6cbf65cc]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az272-684 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.190 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.262 |
| Python 3.8.10 | 132.997 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.256 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.510 |
| Python 3.8.10 | 273.281 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.287 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.514 |
| Python 3.8.10 | 262.007 |

