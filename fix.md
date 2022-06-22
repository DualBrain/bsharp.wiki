Return the truncated integer part of X.

`FIX(X)` is equivalent to `SGN(X)*INT(ABS(X))`. The difference between `FIX` and `INT` is that `FIX` does not round off negative numbers to their next lower number.
