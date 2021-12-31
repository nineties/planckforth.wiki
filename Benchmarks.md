# Environment

- Commit: [[c63502f61a1b4f4d40636f06f932641a8147b250|https://github.com/nineties/planckforth/commit/c63502f61a1b4f4d40636f06f932641a8147b250]]
- Intel(R) Xeon(R) Platinum 8272CL CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az182-150 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.208 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.295 |
| Python 3.8.10 | 156.298 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.309 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.530 |
| Python 3.8.10 | 313.420 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.308 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.552 |
| Python 3.8.10 | 307.641 |

