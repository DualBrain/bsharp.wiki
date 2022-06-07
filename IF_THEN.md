# IF...THEN

Executes a statement or statement block depending on specified conditions.

```vb

IF condition1 THEN
   [statementblock-1]
[ELSEIF condition2 THEN
   [statementblock-2]]...
[ELSE
   [statementblock-n]]
END IF
 
IF condition THEN statements [ELSE statements]

```

`condition` and `condition2` represent any expression that can be evaluated to a true (nonzero) or false (zero) result.  `statementblock-1`,  `statementblock-2`,  `statementblock-n` are one or more statements on one or more lines.  `statements` represent one or more statements, separated by colons.

### Example

```vb

INPUT "1 or 2? ", i%
IF i% = 1 OR i% = 2 THEN
  PRINT "OK"
ELSE
  PRINT "Out of range"
END IF

```
