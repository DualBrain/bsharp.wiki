The `ABS` function returns the unsigned numerical value of a varaible or literal value.

## Syntax

```vb

positive = ABS(numericalValue)

```

## Description

* `ABS` always returns positive numerical values. The value can be any numerical type.
* Often used to keep a value positive when necessary in a program.
* Use [SGN](SGN) to determine a value's sign when necessary.

## Example

Finding the absolute value of positive and negative numerical values.

```vb

a = -6
b = -7
c = 8
IF a < 0 THEN a = ABS(a)
b = ABS(b)
c = ABS(c)
PRINT a, b, c 

```

## See Also

* [SGN](SGN), [DIM](DIM)
