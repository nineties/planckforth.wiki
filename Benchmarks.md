# Environment

- Commit: [[909c185cc94f5f5bf0334ef0226043597c7fa234|https://github.com/nineties/planckforth/commit/909c185cc94f5f5bf0334ef0226043597c7fa234]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az272-870 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.234 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.328 |
| Python 3.8.10 | 175.631 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.340 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.625 |
| Python 3.8.10 | 339.805 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.335 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.634 |
| Python 3.8.10 | 338.460 |

