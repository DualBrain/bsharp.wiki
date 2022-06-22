`STOP`

To terminate program execution and return to command level.

`STOP` statements may be used anywhere in a program to terminate execution. When a `STOP` is encountered, the following message is printed:

`Break in line nnnnn`
Unlike the `END` statement, the `STOP` statement does not close files.

GW-BASIC always returns to command level after a `STOP` is executed. Execution is resumed by issuing a `CONT` command.

```vb
10 INPUT A, B, C
20 K=A^2*5.3: L=B^3/.26
30 STOP
40 M=C*K+100: PRINT M
```
