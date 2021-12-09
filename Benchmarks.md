# Environment

- Commit: [[f0cc87b375f471c11daf7cc15458cd6bda958f35|https://github.com/nineties/planckforth/commit/f0cc87b375f471c11daf7cc15458cd6bda958f35]]
- Intel(R) Xeon(R) CPU E5-2673 v3 @ 2.40GHz
- 6.78898 GB
- Linux fv-az129-484 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.210 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.367 |
| Python 3.8.10 | 174.014 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.339 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.632 |
| Python 3.8.10 | 352.703 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.349 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.647 |
| Python 3.8.10 | 339.268 |

