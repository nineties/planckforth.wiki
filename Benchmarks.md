# Environment

- Commit: [[c9f098b65e67a521b0374ae461ad16edfc3850df|https://github.com/nineties/planckforth/commit/c9f098b65e67a521b0374ae461ad16edfc3850df]]
- Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz
- 6.78898 GB
- Linux fv-az196-600 5.11.0-1022-azure #23~20.04.1-Ubuntu SMP Fri Nov 19 10:20:52 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.204 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.312 |
| Python 3.8.10 | 158.019 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.311 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.528 |
| Python 3.8.10 | 329.681 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.326 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.570 |
| Python 3.8.10 | 320.126 |

