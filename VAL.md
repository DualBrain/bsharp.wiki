`VAL(x$)`

Returns the numerical value of string `x$`.

The `VAL` function also strips leading blanks, tabs, and line feeds from the argument string. For example, the following line returns `-3`:

`VAL(" -3")`

The `STR$` function (for numeric to string conversion) is the complement to the `VAL(x$)` function.

If the first character of `x$` is not numeric, the `VAL(x$)` will return zero.

```vb
READ NAME$, CITY$, STATE$, ZIP$
IF VAL(ZIP$)<90000 OR VAL(ZIP$)>96699 THEN PRINT NAME$ TAB(25) "OUT OF STATE"
IF VAL(ZIP$)>=90801 AND VAL(ZIP$)<=90815 THEN PRINT NAME$ TAB(25) "LONG BEACH"
```
