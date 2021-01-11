# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| implementation | sec |
|:---------------|----:|
| i386-linux-handwritten | 0.209 |
| c | 0.288 |
| python | 137.778 |

## Fib(20)
`./planck < bootstrap.fs benchmark/fib.fs`

| implementation | sec |
|:---------------|----:|
| i386-linux-handwritten | 0.170 |
| c | 0.295 |
| python | 209.176 |

