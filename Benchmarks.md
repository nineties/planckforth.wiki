# Environment

- Intel(R) Xeon(R) Platinum 8272CL CPU @ 2.60GHz
- 6.79139 GB
- Linux fv-az232-587 5.4.0-1036-azure #38~18.04.1-Ubuntu SMP Wed Jan 6 18:26:30 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.145 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.269 |
| Python 3.6.9 | 117.709 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.283 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.527 |
| Python 3.6.9 | 260.835 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.273 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.507 |
| Python 3.6.9 | 258.410 |

