# Environment

- Commit: [[4bb6829378536f9a1af60b2bc7fa0eae314349f4|https://github.com/nineties/planckforth/commit/4bb6829378536f9a1af60b2bc7fa0eae314349f4]]
- Intel(R) Xeon(R) CPU E5-2673 v3 @ 2.40GHz
- 6.78898 GB
- Linux fv-az129-551 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.209 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.329 |
| Python 3.8.10 | 165.746 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.355 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.609 |
| Python 3.8.10 | 338.014 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.335 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.643 |
| Python 3.8.10 | 324.244 |

