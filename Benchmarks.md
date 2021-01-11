# Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

Average of 3 execution times.

| implementation | sec |
|:---------------|----:|
| i386-linux-handwritten | 0.178 |
| c | 0.299 |
| python | 135.256 |

# Fib(20)
`./planck < bootstrap.fs benchmark/fib.fs`

Average of 3 execution times.

| implementation | sec |
|:---------------|----:|
| i386-linux-handwritten | 0.187 |
| c | 0.298 |
| python | 137.795 |

