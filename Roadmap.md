Future updates for planned releases will be maintained here as the project progresses.

## 0.0.1-beta

Right now mainly referencing [Dartmouth '1964](Dartmouth) and [MBASIC 4K](MBASIC) as inspiration for a starting point (with some bonuses).  Additionally, the focus is on the interpreter side with the .NET compiler catching up as a second phase.

### PLANNED

[X] allow *line numbers*
[X] support *labels*
[X] case-insensitive
[X] [LET](LET) is optional; however, variable types are currently *inferred* based on initial expression type (determined)
[X] `+ - * / \ ^ () = < > >= <= <>`
[X] Operator Precedence ([IMP](IMP), [EQV](EQV), [XOR](XOR), [OR](OR), [AND](AND), [NOT](NOT), `= > >= < <= <>`, `+ - binary`, [MOD](MOD), `\`, `* /`, `+ - unary`, `^`)
[] implement a full screen editor in the REPL (ex. MMBASIC)
[] add support for arrays
[] add support for different numeric types; currently only supports INT32
[] add support for numeric suffix types (beyond string `$`)
[X] [ABS](ABS)
[X] [AND](AND)
[X] [ASC](ASC)
[X] [ATN](ATN)
[X] [CHR$](CHR$)
[] [CLEAR](CLEAR)
[] [CLS](CLS)
[X] [CLS](CLS) *command*
[X] [CONST](CONST)
[X] [COS](COS)
[] [DATA](DATA)
[] [DEF FN](DEF-FN)
[] [DIM](DIM) *array*
[X] [DIM](DIM) *variable declaration*
[X] [EDIT](EDIT) *command*
[X] [END](END)
[X] [EQV](EQV)
[X] [EXP](EXP)
[X] [FOR](FOR)
[X] [FUNCTION](FUNCTION)
[] [GOSUB](GOSUB)
[] [GOTO](GOTO) *line number*
[X] [GOTO](GOTO) *label*
[X] [HEX$](HEX$)
[X] [IF...THEN](IF...THEN)
[X] [IMP](IMP)
[] [INPUT](INPUT)
[] [INSTR](INSTR) (NOTE: Partially implemented; need overloading/optional params.)
[X] [INT](INT)
[] [LBOUND](LBOUND)
[X] [LCASE$](LCASE$)
[X] [LEFT$](LEFT$)
[X] [LEN](LEN)
[X] [LET](LET)
[X] [LIST](LIST) *command*
[X] [LOAD](LOAD) *command*
[X] [LOG](LOG)
[] [MID$](MID$) *function* (NOTE: Partially implemented; need overloading/optional params.)
[] [MID$](MID$) *statement*
[X] [MOD](MOD)
[X] [NEW](NEW) *command*
[X] [NEXT](NEXT)
[X] [NOT](NOT)
[X] [OCT$](OCT$)
[] [OPTION BASE](OPTION-BASE)
[X] [OR](OR)
[X] [PRINT](PRINT)
[X] [QUIT](QUIT) *command*
[] [READ](READ)
[] [REDIM](REDIM)
[] [REM](REM)
[] [RETURN](RETURN) *gosub*
[X] [RETURN](RETURN) *result*
[X] [RIGHT$](RIGHT)
[X] [RND](RND)
[X] [RUN](RUN) *command*
[] [SAVE](SAVE) *command*
[X] [SGN](SGN)
[X] [SIN](SIN)
[X] [SPACE$](SPACE$)
[X] [SPC](SPC)
[X] [SQR](SQR)
[] [STOP](STOP)
[X] [STR$](STR$)
[X] [STRING$](STRING$)
[] [SYSTEM](SYSTEM)
[X] [SYSTEM](SYSTEM) *command*
[X] [TAB](TAB)
[X] [TAN](TAN)
[] [UBOUND](UBOUND)
[X] [UCASE$](UCASE$)
[X] [VAL](VAL)
[X] [WHILE...WEND](WHILE...WEND)
[X] [XOR](XOR)
