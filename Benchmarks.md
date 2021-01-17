# Environment

- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.79139 GB
- Linux fv-az174-371 5.4.0-1036-azure #38~18.04.1-Ubuntu SMP Wed Jan 6 18:26:30 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.207 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.343 |
| Python 3.6.9 | 148.384 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.310 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.604 |
| Python 3.6.9 | 310.254 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.314 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.602 |
| Python 3.6.9 | 298.238 |

