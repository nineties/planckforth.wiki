# Environment

- Commit: [[7dcd4920501dc74c969237b692ca810170fd4b33|https://github.com/nineties/planckforth/commit/7dcd4920501dc74c969237b692ca810170fd4b33]]
- Intel(R) Xeon(R) Platinum 8272CL CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az129-794 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.160 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.247 |
| Python 3.8.10 | 123.511 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.263 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.471 |
| Python 3.8.10 | 247.156 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.287 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.483 |
| Python 3.8.10 | 244.795 |

