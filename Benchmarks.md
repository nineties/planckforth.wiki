# Environment

- Commit: [[4337cedd5f8fb9a900f823a3b5ef2263a854caaf|https://github.com/nineties/planckforth/commit/4337cedd5f8fb9a900f823a3b5ef2263a854caaf]]
- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.79134 GB
- Linux fv-az190-354 5.4.0-1046-azure #48-Ubuntu SMP Tue Apr 13 07:18:42 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.225 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.329 |
| Python 3.8.5 | 153.455 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.339 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.595 |
| Python 3.8.5 | 318.459 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.329 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.626 |
| Python 3.8.5 | 315.072 |

