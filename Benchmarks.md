# Environment

- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.79139 GB
- Linux fv-az54-72 5.4.0-1036-azure #38~18.04.1-Ubuntu SMP Wed Jan 6 18:26:30 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.164 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.225 |
| Python 3.6.9 | 114.080 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.247 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.436 |
| Python 3.6.9 | 250.684 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.235 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.446 |
| Python 3.6.9 | 244.164 |

