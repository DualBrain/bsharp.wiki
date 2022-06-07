Executes a statement or statement block depending on specified conditions.

## Single Line

```vb

IF conditionStatement THEN {code} ELSE {alternativeCode}
IF conditionStatement GOTO lineLabel

```

## Block

```vb

IF conditionStatement THEN
  {code}
  ⋮
ELSEIF conditionStatement2 THEN
  {code}
  ⋮
ELSE
  {code}
  ⋮
END IF

```

### Example

```vb

INPUT "1 or 2? ", i%
IF i% = 1 OR i% = 2 THEN
  PRINT "OK"
ELSE
  PRINT "Out of range"
END IF

```

### Notes

* The *conditionStatement* evaluation by [IF](IF) must be true (-1) or a **non-zero numerical value** for the [THEN](THEN) {code} to be executed.
* Multiple conditional evaluations can be made using inclusive [AND](AND_(boolean)) or alternative [OR](OR_(boolean)) conditional expressions.
[THEN](THEN) is not required when [GOTO](GOTO) is used to send program flow to a line number or label.
* [IF](IF) statements can also have alternative evaluations using [ELSEIF](ELSEIF) and [ELSE](https://wiki.qb64.dev/qb64wiki/index.php/ELSE) conditions.
* When the [IF](IF) statement and/or code to be run is more than code line, an [END IF](END_IF) statement must be used.
* With multiple code lines to run, end the IF statement with THEN and place all of the code on lines below that line.
* Multiple code line block statements require that the IF...THEN, [ELSEIF](ELSEIF), [ELSE](ELSE) and [END IF](END_IF) be on separate lines.
* Use [colons](COLON) to execute multiple statements in a single-line [IF](IF) statement.
* **NOTE:** [STRING](STRING) values can only be evaluated in an [IF](IF) statement if a value is compared to a literal or [CHR$](CHR$) string value. Use [LEN](LEN) or [ASC](ASC) to compare strings numerically.

### See Also

* [ELSEIF](ELSEIF), [ELSE](ELSE)
* [AND (boolean)](AND_(boolean)), [OR (boolean)](OR_(boolean))
* [NOT](NOT), [GOTO](GOTO)
* [SELECT CASE](SELECT_CASE)
* [Boolean](BOOLEAN) (numerical comparisons return a true or false value)
