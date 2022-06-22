`GOTO line number`

To branch unconditionally out of the normal program sequence to a specified line number.

`line number` is any valid line number within the program.

If `line number` is an executable statement, that statement and those following are executed. If it is a non-executable statement, execution proceeds at the first executable statement encountered after line number.

```vb

ReadValue:
  READ R
  PRINT "R ="; R;
  A = 3.14 * R ^ 2
  PRINT "AREA ="; A
  GOTO ReadValue

DATA 5, 7, 12
```

Outputs:

```text
 R = 5 AREA = 78.5
 R = 7 AREA = 153.86
 R = 12 AREA = 452.16
 Out of data in 10
 ```

The `out of data` advisory is generated when the program attempts to read a fourth `DATA` statement (which does not exist).
