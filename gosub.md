`GOSUB line number`
`RETURN [line number]`

To branch to, and return from, a subroutine.

`line number` is the first line number of the subroutine.

A subroutine may be called any number of times in a program, and a subroutine may be called from within another subroutine. Such nesting of subroutines is limited only by available memory.

A `RETURN` statement in a subroutine causes GW-BASIC to return to the statement following the most recent `GOSUB` statement. A subroutine can contain more than one `RETURN` statement, should logic dictate a `RETURN` at different points in the subroutine.

Subroutines can appear anywhere in the program, but must be readily distinguishable from the main program.

To prevent inadvertent entry, precede the subroutine by a `STOP`, `END`, or `GOTO` statement to direct program control around the subroutine.

```vb
GOSUB Subroutine
PRINT "BACK FROM SUBROUTINE"
END

Subroutine:
  PRINT "SUBROUTINE";
  PRINT " IN";
  PRINT " PROGRESS"
  RETURN
```
