# Environment

- Commit: [[03c10d094d43f6e3549a9e685767bf628331ea74|https://github.com/nineties/planckforth/commit/03c10d094d43f6e3549a9e685767bf628331ea74]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az199-142 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.181 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.286 |
| Python 3.8.10 | 167.307 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.331 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.539 |
| Python 3.8.10 | 338.250 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.279 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.542 |
| Python 3.8.10 | 338.990 |

