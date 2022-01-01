# Environment

- Commit: [[3ec59772c3e2a8bdc6b0a73865a52ac963a1b874|https://github.com/nineties/planckforth/commit/3ec59772c3e2a8bdc6b0a73865a52ac963a1b874]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az199-142 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.242 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.359 |
| Python 3.8.10 | 199.059 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.381 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.632 |
| Python 3.8.10 | 391.868 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.364 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.650 |
| Python 3.8.10 | 389.852 |

