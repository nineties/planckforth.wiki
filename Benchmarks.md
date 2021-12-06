# Environment

- Commit: [[090d3e1912af2562b6eaf37ae295fa744a0369a3|https://github.com/nineties/planckforth/commit/090d3e1912af2562b6eaf37ae295fa744a0369a3]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az182-595 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.183 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.275 |
| Python 3.8.10 | 145.096 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.319 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.544 |
| Python 3.8.10 | 298.396 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.317 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.557 |
| Python 3.8.10 | 294.825 |

