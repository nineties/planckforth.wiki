# Environment

- Commit: [[3ad520d2758edfa6313950d4119e0cefe379ef1f|https://github.com/nineties/planckforth/commit/3ad520d2758edfa6313950d4119e0cefe379ef1f]]
- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az173-546 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.220 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.329 |
| Python 3.8.10 | 157.565 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.356 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.652 |
| Python 3.8.10 | 325.942 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.345 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.629 |
| Python 3.8.10 | 308.119 |

