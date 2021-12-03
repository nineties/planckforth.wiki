# Environment

- Commit: [[fc6e1c8ad24086f32193adb0d78ed1ab129ff9d0|https://github.com/nineties/planckforth/commit/fc6e1c8ad24086f32193adb0d78ed1ab129ff9d0]]
- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az269-997 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.213 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.336 |
| Python 3.8.10 | 159.013 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.374 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.653 |
| Python 3.8.10 | 323.240 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.343 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.627 |
| Python 3.8.10 | 313.495 |

