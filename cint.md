`CINT(x)`

To round numbers with fractional portions to the next whole number or integer. If `x` is not within the  range of `-32768` to `32767`, an `Overflow` error occurs. See the [FIX](fix) and [INT](int) functions, both of which return integers. See the [CDBL](cdbl) and [CSNG](csng) functions for converting numbers to the double-precision and single-precision data types, respectively.

**Examples:**

```vb
PRINT CINT(45.67)
```

45.67 is rounded up to 46.

**See Also:**

* [PRINT](print)