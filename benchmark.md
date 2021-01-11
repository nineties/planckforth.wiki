# Benchmarks
## Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`
Average of 3 execution times.

| implementation | sec |
|:---------------|----:|
| i386-linux-handwritten | 0.150 |
| c | 0.253 |
| python | 114.178 |

## Fib(20)
`./planck < bootstrap.fs benchmark/fib.fs`
Average of 3 execution times.

| implementation | sec |
|:---------------|----:|
| i386-linux-handwritten | 0.151 |
| c | 0.258 |
| python | 117.135 |

