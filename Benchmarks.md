# Environment

- Commit: [[462551a3e0cd11ea7f143f63ecf356dafa245508|https://github.com/nineties/planckforth/commit/462551a3e0cd11ea7f143f63ecf356dafa245508]]
- Intel(R) Xeon(R) Platinum 8272CL CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az182-595 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.193 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.282 |
| Python 3.8.10 | 134.951 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.311 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.519 |
| Python 3.8.10 | 273.594 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.291 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.531 |
| Python 3.8.10 | 269.246 |

