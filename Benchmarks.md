# Environment

- Commit: [[ec930cd3a13ca4188cac5efaf4ab38d079fb83fd|https://github.com/nineties/planckforth/commit/ec930cd3a13ca4188cac5efaf4ab38d079fb83fd]]
- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az132-383 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.227 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.362 |
| Python 3.8.10 | 160.085 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.338 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.605 |
| Python 3.8.10 | 328.308 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.338 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.620 |
| Python 3.8.10 | 318.440 |

