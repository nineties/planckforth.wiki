# Environment

- Commit: [[62b3e3c2eeeeb018ae5716af823e087f6a2fff67|https://github.com/nineties/planckforth/commit/62b3e3c2eeeeb018ae5716af823e087f6a2fff67]]
- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az182-565 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.204 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.353 |
| Python 3.8.10 | 174.460 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.388 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.648 |
| Python 3.8.10 | 355.585 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.379 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.677 |
| Python 3.8.10 | 344.749 |

