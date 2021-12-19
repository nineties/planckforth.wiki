# Environment

- Commit: [[67c4b25adcecaeb501369a585221dc66427e88d1|https://github.com/nineties/planckforth/commit/67c4b25adcecaeb501369a585221dc66427e88d1]]
- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az132-969 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.172 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.274 |
| Python 3.8.10 | 137.149 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.295 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.498 |
| Python 3.8.10 | 270.145 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.300 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.566 |
| Python 3.8.10 | 269.842 |

