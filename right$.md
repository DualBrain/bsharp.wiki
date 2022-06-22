`RIGHT$(x$,n)`

To return the rightmost `n` characters of string `x$`.

If `n` is equal to or greater than `LEN(x$)`, `RIGHT$` returns `x$`. If `n` equals zero, the null string (length zero) is returned (see the `MID$` and `LEFT$` functions).

```vb
A$ = "DISK BASIC"
PRINT RIGHT$(A$, 5)
```

Prints the rightmost five characters (`BASIC`) in the `A$` string.
