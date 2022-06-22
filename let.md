`[LET] variable=expression`

To assign the value of an expression to a variable.

The word `LET` is optional; that is, the equal sign is sufficient when assigning an expression to a variable name.

The `LET` statement is seldom used. It is included here to ensure compatibility with previous versions of BASIC that require it.

When using `LET`, remember that the type of the variable and the type of the expression must match. If they don't, a `Type mismatch` error occurs.

Both of the following examples are functionally equal.

```vb
LET D = 12
LET E = 12 ^ 2
LET F = 12 ^ 4
LET SUM = D + E + F
```

```vb
D = 12
E = 12 ^ 2
F = 12 ^ 4
SUM = D + E + F
```
