# Environment

- Commit: [[ed61b06184f129d01f8b60efa56edcbb0d9da6a5|https://github.com/nineties/planckforth/commit/ed61b06184f129d01f8b60efa56edcbb0d9da6a5]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az199-7 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.231 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.341 |
| Python 3.8.10 | 170.602 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.357 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.605 |
| Python 3.8.10 | 351.240 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.357 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.678 |
| Python 3.8.10 | 337.296 |

