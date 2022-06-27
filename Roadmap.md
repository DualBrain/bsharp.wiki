Future updates for planned releases will be maintained here as the project progresses.

## 0.0.1-beta

Right now mainly referencing [Dartmouth '1964](Dartmouth) and [MBASIC 4K](MBASIC) as inspiration for a starting point (with some bonuses).  Additionally, the focus is on the interpreter side with the .NET compiler catching up as a second phase.

### PLANNED

* implement a full screen editor in the REPL (ex. MMBASIC)
* add support for arrays
* add support for different numeric types; currently only supports INT32
* add support for numeric suffix types (beyond string `$`)
* [CLEAR](CLEAR)
* [CLS](CLS)
* [DATA](DATA)
* [DEF FN](DEF-FN)
* [DIM](DIM) *array*
* [GOSUB](GOSUB)
* [GOTO](GOTO) *line number*
* [INPUT](INPUT)
* [INSTR](INSTR) (NOTE: Partially implemented; need overloading/optional params.)
* [LBOUND](LBOUND)
* [MID$](MID$) *function* (NOTE: Partially implemented; need overloading/optional params.)
* [MID$](MID$) *statement*
* [OPTION BASE](OPTION-BASE)
* [READ](READ)
* [REDIM](REDIM)
* [REM](REM)
* [RETURN](RETURN)
* [SAVE](SAVE) *command*
* [STOP](STOP)
* [SYSTEM](SYSTEM)
* [UBOUND](UBOUND)
* **MORE**

### DONE

* allow *line numbers*
* support *labels*
* case-insensitive
* [LET](LET) is optional; however, variable types are currently *inferred* based on initial expression type (determined)
* `+ - * / \ ^ () = < > >= <= <>`
* Operator Precedence ([IMP](IMP), [EQV](EQV), [XOR](XOR), [OR](OR), [AND](AND), [NOT](NOT), `= > >= < <= <>`, `+ - binary`, [MOD](MOD), `\`, `* /`, `+ - unary`, `^`)
* [ABS](ABS)
* [AND](AND)
* [ASC](ASC)
* [ATN](ATN)
* [CHR$](CHR$)
* [CLS](CLS) *command*
* [CONST](CONST)
* [COS](COS)
* [DIM](DIM) *variable declaration*
* [EDIT](EDIT) *command*
* [END](END)
* [EQV](EQV)
* [EXP](EXP)
* [FOR](FOR)
* [FUNCTION](FUNCTION)
* [GOTO](GOTO) *label*
* [HEX$](HEX$)
* [IF...THEN](IF...THEN)
* [IMP](IMP)
* [INT](INT)
* [LCASE$](LCASE$)
* [LEFT$](LEFT$)
* [LEN](LEN)
* [LET](LET)
* [LIST](LIST) *command*
* [LOAD](LOAD) *command*
* [LOG](LOG)
* [MOD](MOD)
* [NEW](NEW) *command*
* [NEXT](NEXT)
* [NOT](NOT)
* [OCT$](OCT$)
* [OR](OR)
* [PRINT](PRINT)
* [QUIT](QUIT) *command*
* [RIGHT$](RIGHT)
* [RND](RND)
* [RUN](RUN) *command*
* [SGN](SGN)
* [SIN](SIN)
* [SPACE$](SPACE$)
* [SPC](SPC)
* [SQR](SQR)
* [STR$](STR$)
* [STRING$](STRING$)
* [SYSTEM](SYSTEM) *command*
* [TAB](TAB)
* [TAN](TAN)
* [UCASE$](UCASE$)
* [VAL](VAL)
* [WHILE...WEND](WHILE...WEND)
* [XOR](XOR)
