`v=ERR`
`v=ERL`

To return the error code (`ERR`) and line number (`ERL`) associated with an error.

The variable `ERR` contains the error code for the last occurrence of an error. All the error codes and their definitions are listed in Appendix A of the GW-BASIC User's Guide.

The variable `ERL` contains the line number of the line in which the error was detected.

The `ERR` and `ERL` variables are usually used in `IF`-`THEN`, or `ON ERROR...GOTO`, or `GOSUB` statements to direct program flow in error trapping.

```vb
IF ERR=error code THEN GOSUB 4000
IF ERL=line number THEN GOSUB 4010
```

Because `ERL` and `ERR` are reserved variables, neither may appear to the left of the equal sign in a `LET` (assignment) statement.
