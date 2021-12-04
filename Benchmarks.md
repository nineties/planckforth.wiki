# Environment

- Commit: [[887bccb41855dbe73178c6c59dd19c126cbe0785|https://github.com/nineties/planckforth/commit/887bccb41855dbe73178c6c59dd19c126cbe0785]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az278-164 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.239 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.335 |
| Python 3.8.10 | 169.158 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.369 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.648 |
| Python 3.8.10 | 336.328 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.340 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.650 |
| Python 3.8.10 | 318.070 |

