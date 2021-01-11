# Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| implementation | sec |
|:---------------|----:|
| i386-linux-handwritten | 0.178 |
| c | 0.282 |
| python | 135.285 |

# Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| implementation | sec |
|:---------------|----:|
| i386-linux-handwritten | 0.320 |
| c | 0.536 |
| python | 307.253 |

