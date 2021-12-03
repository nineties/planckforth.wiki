# Environment

- Commit: [[a1fa748e98e37d9bc8bf4840ce36d3b8de6570e9|https://github.com/nineties/planckforth/commit/a1fa748e98e37d9bc8bf4840ce36d3b8de6570e9]]
- Intel(R) Xeon(R) Platinum 8272CL CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az132-383 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.168 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.248 |
| Python 3.8.10 | 114.993 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.277 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.448 |
| Python 3.8.10 | 235.988 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.268 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.466 |
| Python 3.8.10 | 231.109 |

