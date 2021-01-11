# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| implementation | sec |
|:---------------|----:|
| i386-linux-handwritten | 0.175 |
| c | 0.288 |
| python | 147.439 |

## Fib(20)
`./planck < bootstrap.fs benchmark/fib.fs`

| implementation | sec |
|:---------------|----:|
| i386-linux-handwritten | 0.173 |
| c | 0.282 |
| python | 144.931 |

