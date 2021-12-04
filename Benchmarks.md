# Environment

- Commit: [[ebda93385942d60033d81e7be11df655573732b8|https://github.com/nineties/planckforth/commit/ebda93385942d60033d81e7be11df655573732b8]]
- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az278-164 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.199 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.336 |
| Python 3.8.10 | 152.023 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.346 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.651 |
| Python 3.8.10 | 318.486 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.327 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.622 |
| Python 3.8.10 | 306.655 |

