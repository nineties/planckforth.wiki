# Environment

- Commit: [[b6f99ebaf41c62410706d07d635a174a9a7a052f|https://github.com/nineties/planckforth/commit/b6f99ebaf41c62410706d07d635a174a9a7a052f]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az272-541 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.215 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.299 |
| Python 3.8.10 | 161.302 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.394 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.646 |
| Python 3.8.10 | 314.970 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.345 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.620 |
| Python 3.8.10 | 331.982 |

