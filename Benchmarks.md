# Environment

- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.7914 GB
- Linux fv-az183-750 5.4.0-1032-azure #33~18.04.1-Ubuntu SMP Tue Nov 17 11:40:52 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.166 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.269 |
| Python 3.6.9 | 120.681 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.290 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.524 |
| Python 3.6.9 | 279.462 |

