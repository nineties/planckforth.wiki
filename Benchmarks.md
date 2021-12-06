# Environment

- Commit: [[7914c1505768e426da0ba60fecf3d20d8d46cef9|https://github.com/nineties/planckforth/commit/7914c1505768e426da0ba60fecf3d20d8d46cef9]]
- Intel(R) Xeon(R) CPU E5-2673 v3 @ 2.40GHz
- 6.78898 GB
- Linux fv-az278-164 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.214 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.334 |
| Python 3.8.10 | 167.150 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.345 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.602 |
| Python 3.8.10 | 333.965 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.346 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.636 |
| Python 3.8.10 | 328.091 |

