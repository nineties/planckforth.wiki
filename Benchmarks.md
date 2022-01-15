# Environment

- Commit: [[ca90c5df387a11290dfe7d0d360320b1fd1e2f89|https://github.com/nineties/planckforth/commit/ca90c5df387a11290dfe7d0d360320b1fd1e2f89]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az272-145 5.11.0-1025-azure #27~20.04.1-Ubuntu SMP Fri Jan 7 15:02:06 UTC 2022 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.178 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.297 |
| Python 3.8.10 | 164.558 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.342 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.518 |
| Python 3.8.10 | 317.565 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.318 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.558 |
| Python 3.8.10 | 310.860 |

