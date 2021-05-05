# Environment

- Commit: 
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.79134 GB
- Linux fv-az278-574 5.4.0-1046-azure #48-Ubuntu SMP Tue Apr 13 07:18:42 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.211 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.323 |
| Python 3.8.5 | 165.177 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.360 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.615 |
| Python 3.8.5 | 347.501 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.357 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.636 |
| Python 3.8.5 | 327.553 |

