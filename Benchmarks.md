# Environment

- Commit: [[69d1d39754d6d54b1d61feb7bc5f3bcb54898f53|https://github.com/nineties/planckforth/commit/69d1d39754d6d54b1d61feb7bc5f3bcb54898f53]]
- Intel(R) Xeon(R) Platinum 8272CL CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az193-230 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.197 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.282 |
| Python 3.8.10 | 129.567 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.326 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.506 |
| Python 3.8.10 | 275.181 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.295 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.530 |
| Python 3.8.10 | 263.840 |

