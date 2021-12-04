# Environment

- Commit: [[c4948e468fc5bc5edd4289dc034c4c1c99c1eb19|https://github.com/nineties/planckforth/commit/c4948e468fc5bc5edd4289dc034c4c1c99c1eb19]]
- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az129-551 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.214 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.333 |
| Python 3.8.10 | 158.269 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.339 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.595 |
| Python 3.8.10 | 328.934 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.351 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.638 |
| Python 3.8.10 | 315.830 |

