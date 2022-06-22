`STR$(x)`

To return a string representation of the value of `x`.

`STR$(x)` is the complementary function to `VAL(x$)` (see the `VAL` function).

```vb
5 REM ARITHMETIC FOR KIDS
10 N = 20
20 ON LEN(STR$(N)) GOSUB 30, 40, 50
```

This program branches to various subroutines, depending on the number of digits the number provided.
