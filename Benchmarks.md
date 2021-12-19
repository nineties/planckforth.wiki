# Environment

- Commit: [[79ff253b9cfe4297eb2e31e192a94584808f036d|https://github.com/nineties/planckforth/commit/79ff253b9cfe4297eb2e31e192a94584808f036d]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az275-339 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.210 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.346 |
| Python 3.8.10 | 171.145 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.359 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.605 |
| Python 3.8.10 | 336.290 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.330 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.664 |
| Python 3.8.10 | 321.850 |

