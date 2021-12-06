# Environment

- Commit: [[59feb32ddc35fba60e696630fc6c7e5f0139b71b|https://github.com/nineties/planckforth/commit/59feb32ddc35fba60e696630fc6c7e5f0139b71b]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az272-684 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.219 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.348 |
| Python 3.8.10 | 168.004 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.312 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.612 |
| Python 3.8.10 | 346.856 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.358 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.643 |
| Python 3.8.10 | 332.797 |

