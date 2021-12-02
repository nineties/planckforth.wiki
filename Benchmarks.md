# Environment

- Commit: [[4969a37e2b1d8449998615b7640975562c23fdf9|https://github.com/nineties/planckforth/commit/4969a37e2b1d8449998615b7640975562c23fdf9]]
- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az269-991 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.186 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.296 |
| Python 3.8.10 | 136.137 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.312 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.578 |
| Python 3.8.10 | 295.464 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.276 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.537 |
| Python 3.8.10 | 274.338 |

