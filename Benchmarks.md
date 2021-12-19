# Environment

- Commit: [[8f97e3fd6528d599f59ed20142e08eda0f5cd9ff|https://github.com/nineties/planckforth/commit/8f97e3fd6528d599f59ed20142e08eda0f5cd9ff]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az269-286 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.228 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.363 |
| Python 3.8.10 | 166.200 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.345 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.599 |
| Python 3.8.10 | 326.619 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.306 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.612 |
| Python 3.8.10 | 317.500 |

