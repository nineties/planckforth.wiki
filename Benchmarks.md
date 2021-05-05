# Environment

- Commit: [[49c66d645a362828bd6c5be18c1ec3cf016b4981|https://github.com/nineties/planckforth/commit/49c66d645a362828bd6c5be18c1ec3cf016b4981]]
- Intel(R) Xeon(R) CPU E5-2673 v3 @ 2.40GHz
- 6.79134 GB
- Linux fv-az193-336 5.4.0-1046-azure #48-Ubuntu SMP Tue Apr 13 07:18:42 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.179 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.291 |
| Python 3.8.5 | 144.214 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.292 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.527 |
| Python 3.8.5 | 293.950 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.304 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.545 |
| Python 3.8.5 | 291.871 |

