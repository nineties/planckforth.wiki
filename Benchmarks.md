# Environment

- Intel(R) Xeon(R) CPU E5-2673 v3 @ 2.40GHz
- 6.79139 GB
- Linux fv-az120-420 5.4.0-1036-azure #38~18.04.1-Ubuntu SMP Wed Jan 6 18:26:30 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.177 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.268 |
| Python 3.6.9 | 136.260 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.307 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.526 |
| Python 3.6.9 | 298.051 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.309 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.556 |
| Python 3.6.9 | 292.979 |

