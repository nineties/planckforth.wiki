# Environment

- Commit: [[6f058885fc806df37747ed49d4b56cab6e526a15|https://github.com/nineties/planckforth/commit/6f058885fc806df37747ed49d4b56cab6e526a15]]
- Intel(R) Xeon(R) Platinum 8272CL CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az129-551 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.194 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.267 |
| Python 3.8.10 | 127.293 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.295 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.494 |
| Python 3.8.10 | 264.458 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.294 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.513 |
| Python 3.8.10 | 262.438 |

