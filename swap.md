`SWAP variable1,variable2`

To exchange the values of two variables.

Any type variable may be swapped (integer, single-precision, double-precision, string), but the two variables must be of the same type or a `Type mismatch` error results.

```vb
A$ = "ONE ": B$ = "ALL ": C$ = "FOR "
PRINT A$ C$ B$
SWAP A$, B$
PRINT A$ C$ B$
```

Outputs:

```text
ONE FOR ALL
ALL FOR ONE
```

The line containining `SWAP` swaps the values in the `A$` and `B$` strings.
