# Environment

- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.7914 GB
- Linux fv-az281-101 5.4.0-1032-azure #33~18.04.1-Ubuntu SMP Tue Nov 17 11:40:52 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.154 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.241 |
| Python 3.6.9 | 110.177 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.263 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.516 |
| Python 3.6.9 | 264.725 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.251 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.468 |
| Python 3.6.9 | 230.253 |

