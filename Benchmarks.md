# Environment

- Commit: [[305c00b956d81103f047594b2dce332202807fde|https://github.com/nineties/planckforth/commit/305c00b956d81103f047594b2dce332202807fde]]
- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az129-484 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.226 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.344 |
| Python 3.8.10 | 163.528 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.344 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.643 |
| Python 3.8.10 | 331.299 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.346 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.652 |
| Python 3.8.10 | 327.357 |

