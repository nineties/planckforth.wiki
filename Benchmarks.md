# Environment

- Commit: [[8a3d114ae533897b5c2cd8748ce88a0a20fc697b|https://github.com/nineties/planckforth/commit/8a3d114ae533897b5c2cd8748ce88a0a20fc697b]]
- Intel(R) Xeon(R) CPU E5-2673 v3 @ 2.40GHz
- 6.78898 GB
- Linux fv-az275-807 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.216 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.328 |
| Python 3.8.10 | 157.255 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.355 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.592 |
| Python 3.8.10 | 326.165 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.331 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.620 |
| Python 3.8.10 | 313.275 |

