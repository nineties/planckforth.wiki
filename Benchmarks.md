# Environment

- Commit: [[03b2ab4cacde9bdd03822ffe6bb8f75eaeb51880|https://github.com/nineties/planckforth/commit/03b2ab4cacde9bdd03822ffe6bb8f75eaeb51880]]
- Intel(R) Xeon(R) CPU E5-2673 v3 @ 2.40GHz
- 6.78898 GB
- Linux fv-az275-339 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.227 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.330 |
| Python 3.8.10 | 162.409 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.329 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.582 |
| Python 3.8.10 | 324.114 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.326 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.623 |
| Python 3.8.10 | 315.920 |

