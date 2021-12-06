# Environment

- Commit: [[32baf5e2d1660225ba36028851ed82b65368492f|https://github.com/nineties/planckforth/commit/32baf5e2d1660225ba36028851ed82b65368492f]]
- Intel(R) Xeon(R) CPU E5-2673 v3 @ 2.40GHz
- 6.78898 GB
- Linux fv-az129-551 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.206 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.340 |
| Python 3.8.10 | 167.328 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.352 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.621 |
| Python 3.8.10 | 344.423 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.347 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.653 |
| Python 3.8.10 | 328.918 |

