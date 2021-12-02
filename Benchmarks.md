# Environment

- Commit: [[691c02e23bbb0228e9986593e4294ccf5af03afc|https://github.com/nineties/planckforth/commit/691c02e23bbb0228e9986593e4294ccf5af03afc]]
- Intel(R) Xeon(R) CPU E5-2673 v3 @ 2.40GHz
- 6.78898 GB
- Linux fv-az278-164 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.213 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.326 |
| Python 3.8.10 | 162.578 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.344 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.610 |
| Python 3.8.10 | 331.364 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.359 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.635 |
| Python 3.8.10 | 328.026 |

