# Environment

- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.79134 GB
- Linux fv-az278-574 5.4.0-1046-azure #48-Ubuntu SMP Tue Apr 13 07:18:42 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.205 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.309 |
| Python 3.8.5 | 155.008 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.347 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.624 |
| Python 3.8.5 | 318.848 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.322 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.608 |
| Python 3.8.5 | 313.843 |

