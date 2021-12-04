# Environment

- Commit: [[bfd136f0ed150a7377031c83a29ed387d52349d4|https://github.com/nineties/planckforth/commit/bfd136f0ed150a7377031c83a29ed387d52349d4]]
- Intel(R) Xeon(R) CPU E5-2673 v3 @ 2.40GHz
- 6.78898 GB
- Linux fv-az129-551 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.212 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.335 |
| Python 3.8.10 | 164.928 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.347 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.653 |
| Python 3.8.10 | 334.225 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.349 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.640 |
| Python 3.8.10 | 325.271 |

