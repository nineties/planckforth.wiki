# Environment

- Commit: [[deb3322cd8e97fe05e7ce7c1aa432fd76d6ada61|https://github.com/nineties/planckforth/commit/deb3322cd8e97fe05e7ce7c1aa432fd76d6ada61]]
- Intel(R) Xeon(R) Platinum 8272CL CPU @ 2.60GHz
- 6.78124 GB
- Linux fv-az249-909 5.15.0-1017-azure #20~20.04.1-Ubuntu SMP Fri Aug 5 12:16:53 UTC 2022 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.185 |
| gcc (Ubuntu 9.4.0-1ubuntu1~20.04.1) 9.4.0 | 0.288 |
| Python 3.8.10 | 154.607 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.326 |
| gcc (Ubuntu 9.4.0-1ubuntu1~20.04.1) 9.4.0 | 0.526 |
| Python 3.8.10 | 303.936 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.292 |
| gcc (Ubuntu 9.4.0-1ubuntu1~20.04.1) 9.4.0 | 0.552 |
| Python 3.8.10 | 289.729 |

