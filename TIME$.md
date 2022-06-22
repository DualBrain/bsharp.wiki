`string exp=TIME$`

To retrieve the current time.

The current time is fetched and assigned to the string variable if `TIME$` is the expression in a `LET` or `PRINT` statement.

`TIME$` returns an 8-character string in the form `hh:mm:ss`.

The following program displays the current date and time on the 25th line of the screen and will sound on the minute and half minute.

```vb
10 KEY OFF: SCREEN 0: WIDTH 80: CLS
20 LOCATE 25, 5
30 PRINT DATE$, TIME$;
40 SEC=VAL(MID$(TIME$, 7, 2))
50 IF SEC=SSEC THEN 20 ELSE SSEC=SEC
60 IF SEC=0 THEN 1010
70 IF SEC=30 THEN 1020
80 IF SEC<57 THEN 20
1000 SOUND 1000, 2: GOTO 20
1010 SOUND 2000, 8: GOTO 20
1020 SOUND 400, 4: GOTO 20
```
