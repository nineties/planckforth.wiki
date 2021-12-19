# Environment

- Commit: [[3ea474ed49b73a04e26f5d42798e03b23114fd73|https://github.com/nineties/planckforth/commit/3ea474ed49b73a04e26f5d42798e03b23114fd73]]
- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az193-334 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.238 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.348 |
| Python 3.8.10 | 169.901 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.379 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.668 |
| Python 3.8.10 | 338.876 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.381 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.714 |
| Python 3.8.10 | 330.660 |

