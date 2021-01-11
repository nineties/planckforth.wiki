# Bootstrap Time
`./planck < bootstrap.fs benchmark/nop.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.189 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.291 |
| Python 3.6.9 | 147.990 |

# Fib(30)
`./planck < bootstrap.fs benchmark/fib.fs`

| runtime implementation | execution time (sec) |
|:-----------------------|---------------------:|
| i386-linux-handwritten | 0.323 |
| gcc (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0 | 0.575 |
| Python 3.6.9 | 327.552 |

