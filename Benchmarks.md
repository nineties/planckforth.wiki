# Environment

- Commit: [[e25c3c3a393fc35d61d71273e53ccc414891348a|https://github.com/nineties/planckforth/commit/e25c3c3a393fc35d61d71273e53ccc414891348a]]
- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az272-684 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.225 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.330 |
| Python 3.8.10 | 150.264 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.338 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.568 |
| Python 3.8.10 | 307.202 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.311 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.590 |
| Python 3.8.10 | 312.766 |

