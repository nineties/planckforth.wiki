# Environment

- Intel(R) Xeon(R) CPU E5-2673 v3 @ 2.40GHz
- 6.7914 GB
- Linux fv-az16-897 5.4.0-1032-azure #33~18.04.1-Ubuntu SMP Tue Nov 17 11:40:52 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.180 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.295 |
| Python 3.6.9 | 139.669 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.315 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.557 |
| Python 3.6.9 | 308.728 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.308 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.563 |
| Python 3.6.9 | 293.633 |

