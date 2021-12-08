# Environment

- Commit: [[81902f86560dbb91925aa8a166947f81e9bb59fa|https://github.com/nineties/planckforth/commit/81902f86560dbb91925aa8a166947f81e9bb59fa]]
- Intel(R) Xeon(R) Platinum 8171M CPU @ 2.60GHz
- 6.78898 GB
- Linux fv-az129-484 5.11.0-1021-azure #22~20.04.1-Ubuntu SMP Fri Oct 29 01:11:25 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.197 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.332 |
| Python 3.8.10 | 161.260 |

## Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.348 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.609 |
| Python 3.8.10 | 328.614 |

## Matmul
`./planck < bootstrap.fs benchmark/matmul.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.343 |
| gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0 | 0.652 |
| Python 3.8.10 | 331.387 |

