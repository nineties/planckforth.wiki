# Environment

- Commit: [[d0bc652c5df4f6524669596645e5a2cc6a61a117|https://github.com/nineties/planckforth/commit/d0bc652c5df4f6524669596645e5a2cc6a61a117]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az199-844 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.198 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.335 |
| Python 3.8.10 | 168.790 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.331 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.576 |
| Python 3.8.10 | 334.842 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.340 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.621 |
| Python 3.8.10 | 319.714 |

