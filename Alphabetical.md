## A

* [ABS](ABS) *function* converts any negative numerical value to a positive value.
* [ABSOLUTE](CALL_ABSOLUTE) *statement* is used to access computer interrupt registers.
* [ACCESS](ACCESS_FILE) *file statement* sets the read and write access of a file when opened.
* [AND](AND) *logical operator* is used to compare two numerical values bitwise or *conditional operator* is used to include another evaluation in an [IF...THEN](IF...THEN) or [Boolean](BOOLEAN) statement.
* [APPEND](APPEND_FILE) *file mode* creates a new file or allows an existing file to have data added using [WRITE](WRITE_FILE) or [PRINT](PRINT_FILE)
* [AS](AS) is used to denote a variable type or file number.
* [ASC](ASC) *function* returns the [ASCII](ASCII) code number of a text [string](STRING) character.
* [ATN](ATN) *function* or arctangent returns the angle in radians of a numerical [tangent](TAN) value.

## B

* [BEEP](BEEP) *statement* creates an error sound of a fixed duration.
* [BINARY](BINARY_FILE) *file mode* creates or opens an existing file for [read](GET_FILE) and [write](PUT_FILE) byte-wise access.
* [BLOAD](BLOAD) *statement* transfers the contents of a [BINARY](BINARY_FILE) [BSAVE](BSAVE) file to a specific [array](ARRAYS).
* [BSAVE](BSAVE) *statement* transfers the contents of an [array](ARRAYS) to a specified size [BINARY](BINARY_FILE) file.
* [BYVAL](BYVAL) *statement* assigns a numerical variable value by its value, not the name.

## C
 
* [CALL](CALL) *statement* optional statement that sends the program to a [SUB](SUB) procedure. Requires parameters be enclosed in brackets(parenthesis).
* [CALL ABSOLUTE](CALL_ABSOLUTE) *statement* is used to access computer interrupt registers.
* [CALLS](CALLS) (non-BASIC call statement)
* [CASE](CASE) ([SELECT CASE](SELECT_CASE) condition) designates specific conditions in a [SELECT CASE](SELECT_CASE) statement block.
* [CASE ELSE](CASE_ELSE) ([SELECT CASE](SELECT_CASE) condition) designates an alternative condition to be evaluated in a [SELECT CASE](SELECT_CASE) statement block.
* [CASE IS](CASE_IS) ([SELECT CASE](SELECT_CASE) condition) designates specific conditions in a [SELECT CASE](SELECT_CASE) statement block.
* [CDBL](CDBL) *function* returns the closest [DOUBLE](DOUBLE) value of a number.
* [CDECL](CDECL)
* [CHAIN](CHAIN) *statement* sends a program to another specified program module or compiled program.
* [CHDIR](CHDIR) *statement* changes the current program path for file access.
* [CHR$](CHR) *function* returns a text [string](STRING) character by the specified [ASCII](ASCII) code number.
* [CINT](CINT) *function* returns the closest [INTEGER](INTEGER) value of a numerical value.
* [CIRCLE](CIRCLE) *statement* creates a circle, ellipse or arc at a designated graphical coordinate position.
* [CLEAR](CLEAR) *statement* sets all variable and array values to zero number values or empty [STRINGs](STRING).
* [CLNG](CLNG) *function* returns the closest [LONG](LONG) value of a numerical value.
* [CLOSE](CLOSE) *statement* closes specific file number(s) or all files when a number is not specified.
* [CLS](CLS) *statement* clears a program [screen](SCREEN), [VIEW](VIEW) port or [WINDOW](WINDOW).
* [COLOR](COLOR) *statement* sets the current text foreground and/or background color to be used.
* [COMMAND$](COMMAND) *function* returns the command line arguments passed when a program is run.
* [COMMON](COMMON) *statement* sets a variable name as shared by [CHAINed](CHAIN) program modules.
* [CONST](CONST) *statement* sets a variable name and its value as a constant value to be used by all procedures.
* [COS](COS) *function* returns the cosine of a radian angle value.
* [CSNG](CSNG) *function* returns the closest [SINGLE](SINGLE) value of a numerical value.
* [CSRLIN](CSRLIN) *function* returns the present [PRINT](PRINT) cursor text row [SCREEN](SCREEN) coordinate position.
* [CVD](CVD) *function* returns the [DOUBLE](DOUBLE) numerical value of an 8 byte [MKD$](MKD) [string](STRING).
* [CVDMBF](CVDMBF) *function* returns the [DOUBLE](DOUBLE) numerical value of a [Microsoft Binary Format](MKDMBF) [string](STRING).
* [CVI](CVI) *function* returns the [INTEGER](INTEGER) numerical value of a 2 byte [MKI$](MKI) [string](STRING).
* [CVL](CVL) *function* returns the [LONG](LONG) numerical value of a 4 byte [MKL$](MKL) [string](STRING).
* [CVS](CVS) *function* returns the [SINGLE](SINGLE) numerical value of a 4 byte [MKS$](MKS) [string](STRING).
* [CVSMBF](CVSMBF) *function* returns the [SINGLE](SINGLE) numerical value of a [Microsoft Binary Format](MKSMBF) [string](STRING).
 
## D

* [DATA](DATA) *statement* creates a line of fixed program information separated by commas.
* [DATE$](DATE) *function* returns the present Operating System date [string](STRING) formatted as mm-dd-yyyy.
* [DATE$ *statement*](DATE) sets the date of the Operating System using a mm-dd-yyyy [string](STRING) format.
* [DECLARE] *statement* declares a [SUB](SUB) or [FUNCTION]*function* procedure at the start of a program.
* [DEF SEG](DEF_SEG) *statement* defines a segment in memory to be accessed by a memory procedure.
* [DEFDBL](DEFDBL) *statement* defines a set of undefined variable name starting letters as [DOUBLE](DOUBLE) type numerical values.
* [DEFINT](DEFINT) *statement* defines a set of undefined variable name starting letters as [INTEGER](INTEGER) type numerical values.
* [DEFLNG](DEFLNG) *statement* defines a set of undefined variable name starting letters as [LONG](LONG) type numerical values.
* [DEFSNG](DEFSNG) *statement* defines a set of undefined variable name starting letters as [SINGLE](SINGLE) type numerical values.
* [DEFSTR](DEFSTR) *statement* defines a set of undefined variable name starting letters as [STRING](STRING) type values.
* [DIM](DIM) *statement* defines a variable as a specified type and can size a [STATIC](STATIC) array.
* [DO...LOOP](DO_LOOP) *statement* sets a recursive procedure loop that can be ignored or exited using conditional arguments.
* [DOUBLE](DOUBLE) (numerical type #) 8 byte value limited to values up to 15 decimal places.
* [DRAW](DRAW) *statement* uses a special [string](STRING) format that draws graphical lines in specific directions.
* [$DYNAMIC]($DYNAMIC) ([Metacommand](METACOMMAND)) used at the start of a program to set all program arrays as changeable in size using [REDIM](REDIM).
 
## E
 
* [ELSE](ELSE) ([IF...THEN](IF...THEN) statement) is used to direct program flow when no other condition is evaluated as true.
* [ELSEIF](ELSEIF) ([IF...THEN](IF...THEN) statement) is used with [THEN](THEN) to set alternate conditional evaluations.
* [END](END) *statement* sets the end of a program, sub-procedure, statement block, [DECLARE LIBRARY](DECLARE_LIBRARY) or [TYPE](TYPE) definition.
* [END IF](IF...THEN) *statement* [ENDs](END) an IF...THEN conditional block statement using more than one line of code.
* [ENVIRON](ENVIRON) *statement* temporarily sets an environmental key/pair value.
* [ENVIRON$](ENVIRON) *function* returns a specified string setting or numerical position as an environmental [STRING](STRING) value.
* [EOF](EOF) (file function) returns -1 when a file [INPUT](INPUT_FILE) or [GET](GET) has reached the end of a file.
* [EQV](EQV) (logic operator) is used to compare two numerical values bitwise.
* [ERASE](ERASE) *statement* clears the values from [$STATIC]($STATIC) arrays and completely removes [$DYNAMIC]($DYNAMIC) arrays.
* [ERDEV](ERDEV) *function* returns an error code from the last device to create an error.
* [ERDEV$](ERDEV) *function* returns the 8 character name of the last device to declare an error as a [string](STRING).
* [ERL](ERL) (error function) returns the closest line number before an error occurred if line numbers are used.
* [ERR](ERR) *function* returns the [ERROR code](ERROR_Codes) when a program error occurs.
* [ERROR](ERROR) *statement* sets a specific [ERROR code](ERROR_Codes) to be simulated.
* [EXIT](EXIT) *statement* immediately exits a program [FOR...NEXT](FOR_NEXT), [DO...LOOP](DO_LOOP), [SUB](SUB) or [FUNCTION]*function* procedure.
* [EXP](EXP) *function* returns the value of e to the exponential power specified.
 
## F
 
* [FIELD](FIELD) *statement* defines the variable sizes to be written or read from a file.
* [FILEATTR](FILEATTR) *function* returns the current file access mode.
* [FILES](FILES) *statement* returns a list of files in the current directory path to the [SCREEN](SCREEN).
* [FIX](FIX) *function* returns the rounded [INTEGER](INTEGER) value of a numerical value.
* [FOR...NEXT](FOR_NEXT) *statement* creates a recursive loop procedure that loop a specified number of times.
* [FOR (file statement)](FOR_FILE) used in an [OPEN](OPEN_FILE) file or device statement to indicate the access mode.
* [FRE](FRE) *function* returns the number of bytes of Memory available to running programs.
* [FREEFILE](FREEFILE) (file function) returns a file number that is currently not in use by the Operating System.
* [FUNCTION]*function* (procedure block) sub-procedure that can calculate and return one value to a program in its name.
 
## G
 
* [GET](GET) (file statement) reads a file sequencially or at a specific position and returns the value as the variable type used.
* [GET (graphics statement)](GET_GRAPHICS) maps an area the current [screen's](SCREEN) video information and places it in an [INTEGER](INTEGER) [array](ARRAYS).
* [GOSUB](GOSUB) *statement* sends the program to a designated line label procedure in the main program.
* [GOTO](GOTO) *statement* sends the program to a designated line number or line label in a procedure.
 
## H
 
* [HEX$](HEX) *function* returns the hexadecimal (base 16) [STRING](STRING) representation of the [INTEGER](INTEGER) part of any value.
 
## I
 
* [IF...THEN](IF...THEN) *statement* a conditional block statement used control program flow.
* [IMP](IMP) *logic operator* is used to compare two numerical values bitwise.
* [$INCLUDE](INCLUDE) ([Metacommand](METACOMMAND)) designates a text code library file to include with the program.
* [INKEY$](INKEY) *function* [ASCII](ASCII) returns a [string](STRING) value entry from the keyboard.
* [INP](INP) *function* returns a numerical value from a specified port register address. See [Keyboard scancodes](SCANCODES)
* [INPUT](INPUT) *statement* a user input that returns a value to one or more specified variable(s).
* [INPUT *file mode*](INPUT_FILE) [OPEN](OPEN_FILE) statement that only allows an existing file to be read using [INPUT (file statement)](INPUT_FILE) or [INPUT$](INPUT).
* [INPUT (file statement)](INPUT_FILE) reads a file sequentially using the variable types designated.
* [INPUT$](INPUT) *function* returns a designated number of [string](STRING) bytes from the keyboard entry or a file number.
* [INSTR](INSTR) *function* returns the position in a text [string](STRING) where a character sequence match starts.
* [INT](INT) *function* rounds a numerical value to an [INTEGER](INTEGER) value by removing the decimal point fraction.
* [INTEGER](INTEGER) (% numerical type) 2 byte whole values from -32768 to 32767.
* [INTERRUPT](INTERRUPT) *statement* is used to access computer interrupt registers.
* [INTERRUPTX](INTERRUPTX) *statement* is used to access computer interrupt registers.
* [IOCTL](IOCTL) *statement*
* [IOCTL$](IOCTL) *function*
 
## K
 
* [KEY n](KEY) *statement* used with [ON KEY(n)](ON_KEY) events to assign a "softkey" string to a key or create a user defined key.
* [KEY(n)](KEY) *statement* used with [ON KEY(n)](ON_KEY) events to assign, enable, disable or suspend event trapping.
* [KEY LIST](KEY_LIST) *statement* lists the 12 Function key soft key string assignments going down left side of screen.
* [KILL](KILL) *statement* deletes the specified file without a warning. Remove empty folders with [RMDIR](RMDIR).
 
## L
 
* [LBOUND](LBOUND) *function* returns the lower boundary of the specified array.
* [LCASE$](LCASE) *function* returns the lower case value of a [STRING](STRING).
* [LEFT$](LEFT) *function* returns the specified number of text characters from the left end of a [STRING](STRING).
* [LEN](LEN) *function* returns the length or number of characters in a [STRING](STRING) value in bytes.
* [LET](LET) *statement* assigns a variable a literal value. Not required.
* [LINE](LINE) *statement* creates a graphic line or box on the [SCREEN](SCREEN).
* [LINE INPUT](LINE_INPUT) *statement* user input can be any text character including commas and quotes as a [STRING](STRING) value only.
* [LINE INPUT (file statement)](LINE_INPUT_FILE) returns an entire text file line and returns it as a [STRING](STRING) value.
* [LIST](KEY_LIST) displays the current [ON_KEY](ON_KEY(n)) function key (F1 to F10) "soft key" settings.
* [LOC](LOC) *function* returns the present file byte position or number of bytes in the [OPEN COM](OPEN_COM) buffer.
* [LOCATE](LOCATE) *statement* sets the text cursor's row and column position for a [PRINT](PRINT) or [INPUT](INPUT) statement.
* [LOCK](LOCK) *statement* restricts access to portions or all of a file by other programs or processes.
* [LOF](LOF) *function* returns the size of an [OPEN](OPEN_FILE) file in bytes.
* [LOG](LOG) *function* returns the natural logarithm of a specified numerical value
* [LONG](LONG) (& numerical type) 4 byte whole values from -2147483648 to 2147483647.
* [LOOP](DO_LOOP) (block statement) bottom end of a recursive DO loop.
* [LPOS](LPOS) *function* returns the printer head position.
* [LPRINT](LPRINT) *statement* sends [STRING](STRING) data to the default LPT or USB printer.
* [LPRINT USING](LPRINT_USING) *statement* sends template formatted text to the default LPT or USB printer.
* [LSET](LSET) *statement* left justifies the text in a string so that there are no leading spaces.
* [LTRIM$](LTRIM) *function* returns a [string](STRING) value with no leading spaces.
 
## M
 
* [MID$](MID) *function* returns a designated portion of a [STRING](STRING).
* [MID$ *statement*](MID) redefines existing characters in a [STRING](STRING).
* [MKD$](MKD) *function* returns an 8 byte [ASCII](ASCII) [string](STRING) representation of a [DOUBLE](DOUBLE) numerical value.
* [MKDIR](MKDIR) *statement* creates a new folder in the current or designated program path.
* [MKDMBF$](MKDMBF) *function* returns an 8 byte Microsoft Binary Format [STRING](STRING) representation of a [DOUBLE](DOUBLE) numerical value.
* [MKI$](MKI) *function* returns a 2 byte [ASCII](ASCII) [string](STRING) representation of an [INTEGER](INTEGER).
* [MKL$](MKL) *function* returns a 4 byte [ASCII](ASCII) [string](STRING) representation of a [LONG](LONG) numerical value.
* [MKS$](MKS) *function* returns a 4 byte [ASCII](ASCII) [string](STRING) representation of a [SINGLE](SINGLE) numerical value.
* [MKSMBF$](MKSMBF) *function* returns an 8 byte Microsoft Binary Format [STRING](STRING) representation of a [DOUBLE](DOUBLE) numerical value.
* [MOD](MOD) (math operator) performs integer remainder division on a numerical value.
 
## N
 
* [NAME](NAME) *statement* names an existing file name [AS](AS) a new file name.
* [NEXT](NEXT) *statement* bottom end of a [FOR...NEXT](FOR_NEXT) counter loop to returns to the start or a [RESUME NEXT](RESUME) error.
* [NOT](NOT) (logical operator) inverts the value of a logic operation or returns True when a [boolean](BOOLEAN) evaluation is False.
 
## O
 
* [OCT$](OCT) *function* returns the octal (base 8) [STRING](STRING) representation of the [INTEGER](INTEGER) part of any value.
* [OFF](OFF) (event statement) turns off all [ON](ON) event checking.
* [ON COM(n)](ON_COM) *statement* sets up a COM port event procedure call.
* [ON ERROR](ON_ERROR) *statement* sets up and activates an error event checking procedure call. Use to avoid program errors.
* [ON KEY(n)](ON_KEY) *statement* sets up a keyboard key entry event procedure.
* [ON PEN](ON_PEN) *statement* sets up a pen event procedure call.
* [ON PLAY(n)](ON_PLAY) *statement* sets up a [PLAY](PLAY) event procedure call.
* [ON STRIG(n)](ON_STRIG) *statement* sets up a joystick button event procedure call.
* [ON TIMER(n)](ON_TIMER) *statement* sets up a timed event procedure call.
* [ON UEVENT](ON_UEVENT) *statement*
* [ON...GOSUB](ON_GOSUB) *statement* sets up a numerical event procedure call.
* [ON...GOTO](ON_GOTO) *statement* sets up a numerical event procedure call.
* [OPEN](OPEN_FILE) (file statement) opens a file name for an access mode with a specific file number.
* [OPEN COM](OPEN_COM) *statement* opens a serial communication port for access at a certain speed and mode.
* [OPTION BASE](OPTION_BASE) *statement* can set the lower boundary of all arrays to 1.
* [OR](OR) *logic operator* is used to compare two numerical values bitwise or *conditonal operator* is used to include an alternative evaluation in an [IF...THEN](IF...THEN) or [Boolean](BOOLEAN) statement.
* [OUT](OUT) *statement* writes numerical data to a specified register port.
* [OUTPUT](OUTPUT_FILE) *file mode* creates a new file or clears all data from an existing file to acess the file sequencially.
 
## P
 
* [PAINT](PAINT) *statement* fills an enclosed area of a graphics [screen](SCREEN) with a color until it encounters a specific colored border.
* [PALETTE](PALETTE) *statement* sets the Red, Green and Blue color attribute intensities using a RGB multiplier calculation.
* [PALETTE USING](PALETTE_USING) *statement* sets the color intensity settings using a designated [array](ARRAYS).
* [PCOPY](PCOPY) *statement* swaps two designated memory page images when page swapping is enabled in the [SCREEN](SCREEN) statement.
* [PEEK](PEEK) *function* returns a numerical value from a specified segment address in memory.
* [PEN](PEN) *function* returns requested information about the lightpen device used.
* [PEN *statement*](PEN) enables/disables or suspends event trapping of a lightpen device.
* [PLAY(n)](PLAY(n)) *function* returns the number of notes currently in the background music queue.
* [PLAY](PLAY) *statement* uses a special [string](STRING) format that can produce musical tones and effects.
* [PMAP](PMAP) *function* returns the physical or WINDOW view graphic coordinates.
* [POINT](POINT) *function* returns the color attribute number or 32 bit [_RGB32](RGB32) value.
* [POKE](POKE) *statement* writes a numerical value to a specified segment address in memory.
* [POS](POS) *function* returns the current text column position of the text cursor.
* [PRESET](PRESET) *statement* sets a pixel coordinate to the background color unless one is specified.
* [PRINT](PRINT) *statement* prints text [strings](STRING) or numerical values to the [SCREEN](SCREEN).
* [PRINT (file statement)](PRINT_FILE) prints text [strings](STRING) or numerical values to a file.
* [PRINT USING](PRINT_USING) *statement* prints a template formatted [string](STRING) to the [SCREEN](SCREEN).
* [PRINT USING (file statement)](PRINT_USING_FILE) prints a template formatted [string](STRING) to a file.
* [PSET](PSET) *statement* sets a pixel coordinate to the current color unless a color is designated.
* [PUT](PUT) (file I/O statement) writes data sequencially or to a designated position using a variable value.
* [PUT (graphics statement)](PUT_GRAPHICS) places pixel data stored in an [INTEGER](INTEGER) array to a specified area of the [SCREEN](SCREEN).
 
## R

* [RANDOM](RANDOM) *file mode* creates a file or opens an existing file to [read](GET) and [write](PUT) records of a set byte size.
* [RANDOMIZE](RANDOMIZE) *statement* sets the random seed value for a specific sequence of random [RND](RND) values.
* [READ](READ) *statement* reads values from a [DATA](DATA) field. [ACCESS](ACCESS_FILE) READ is used with the [OPEN](OPEN_FILE) statement.
* [REDIM](REDIM) *statement* creates a new [dynamic](DYNAMIC) array.
* [REM](REM) *statement* or an apostrophe tells the program to ignore statements following it on the same line.
* [RESET](RESET) *statement* closes all files and writes the directory information to a diskette before it is removed from a disk drive.
* [RESTORE](RESTORE) *statement* resets the [DATA](DATA) pointer to the start of a designated field of data.
* [RESUME](RESUME) *statement* an [error](ERROR_CODES) handling procedure exit that can send the program to a line number or the [NEXT](NEXT) code line.
* [RETURN](RETURN) *statement* returns the program to the code immediately following a [GOSUB](GOSUB) call.
* [RIGHT$](RIGHT) *function* returns a specific number of text characters from the right end of a [STRING](STRING).
* [RMDIR](RMDIR) *statement* removes an empty folder from the current path or the one designated.
* [RND](RND) *function* returns a random number value from 0 to .9999999.
* [RSET](RSET) *statement* right justifies a string value so that any end spaces are moved to the beginning.
* [RTRIM$](RTRIM) *function* returns a [string](STRING) with all spaces removed from the right end.
* [RUN](RUN) *statement* clears and restarts the program currently in memory or executes another specified program.
 
## S
 
* [SADD](SADD) *function* returns the address of a STRING variable as an offset from the current data segment.
* [SCREEN *function*](SCREEN) can return the [ASCII](ASCII) character code or color of the text at a text designated coordinate.
* [SCREEN](SCREEN) *statement* sets the display mode and size of the program window.
* [SEEK](SEEK) *function* returns the present byte position in an [opened](OPEN_FILE) file.
* [SEEK *statement*](SEEK) moves to a specified position in an [opened](OPEN_FILE) file.
* [SELECT CASE](SELECT_CASE) *statement* a program flow block that can handle numerous conditional evaluations.
* [SETMEM](SETMEM) *function* sets the memory to use.
* [SGN](SGN) *function* returns -1 for negative, 0 for zero, and 1 for positive numerical values.
* [SHARED](SHARED) *statement* designates that a variable can be used by other procedures or the main procedure when in a sub-procedure.
* [SHELL](SHELL) *statement* sends [STRING](STRING) commands to the command line. SHELL calls will not affect the current path.
* [SIGNAL](SIGNAL) (OS 2 event)
* [SIN](SIN) *function* returns the sine of a radian angle.
* [SINGLE](SINGLE) (! numerical type) 4 byte floating decimal point values up to 7 decimal places.
* [SLEEP](SLEEP) *statement* pauses the program for a designated number of seconds or until a key is pressed.
* [SOUND](SOUND) *statement* creates a sound of a specified frequency and duration.
* [SPACE$](SPACE) *function* returns a designated number of spaces to a [STRING](STRING).
* [SPC](SPC) *function* moves the text cursor a number of spaces on the [SCREEN](SCREEN).
* [SQR](SQR) *function* returns the square root of a non-negative number.
* [STATIC](STATIC) *statement* creates a [SUB](SUB) or [FUNCTION]*function* variable that retains its value.
* [$STATIC](STATIC_META) ([Metacommand](METACOMMAND)) used at the start of a program to set all program arrays as unchangeable in size using [DIM](DIM).
* [STEP](STEP) (keyword) move relatively from one graphic position or change the counting increment in a [FOR...NEXT](FOR_NEXT) loop.
* [STICK](STICK) *function* returns the present joystick position.
* [STOP](STOP) *statement* stops a program when troubleshooting or stops an [ON](ON) event.
* [STR$](STR) *function* returns a [string](STRING) value of a number with a leading space when it is positive.
* [STRIG](STRIG) *function* returns the joystick button press values when read.
* [STRIG(n)](STRIG(n)) *statement*
* [STRING](STRING) ($ variable type) one byte text variable with [ASCII](ASCII) code values from 0 to 255.
* [STRING$](STRING) *function* returns a designated number of string characters.
* [SUB](SUB) (procedure block) sub-procedure that can calculate and return multiple parameter values.
* [SWAP](SWAP) *statement* swaps two [string](STRING) or numerical values.
* [SYSTEM](SYSTEM) *statement* ends a program immediately.
 
## T
 
* [TAB](TAB) *function* moves a designated number of columns on the [screen](SCREEN).
* [TAN](TAN) *function* returns the ratio of [SINe](SIN) to [COSine](COS) or tangent value of an angle measured in radians.
* [THEN](THEN) ([IF...THEN](IF...THEN) keyword) must be used in a one line [IF...THEN](IF...THEN) program flow statement.
* [TIME$](TIME) *function* returns the present time setting of the Operating System as a format hh:mm:ss [STRING](STRING).
* [TIMER](TIMER) *function* returns the number of seconds since midnight as a [SINGLE](SINGLE) value.
* [TIMER *statement*](TIMER) events based on the designated time interval and timer number.
* [TO](TO) indicates a range of numerical values or an assignment of one value to another.
* [TYPE](TYPE) (definition) defines a variable type or file record that can include any [STRING](STRING) or numerical types.
 
## U
 
* [UBOUND](UBOUND) *function* returns the upper-most index number of a designated [array](ARRAYS).
* [UCASE$](UCASE) *function* returns an uppercase representation of a specified [STRING](STRING).
* [UEVENT](UEVENT) *statement*
* [UNLOCK](UNLOCK) *statement* unlocks a designated file or portions of it.
* [UNTIL](UNTIL) (condition) evaluates a [DO...LOOP](DO_LOOP) condition until it is True.
 
## V
 
* [VAL](VAL) *function* returns the numerical value of a [string](STRING) number.
* [VARPTR](VARPTR) *function* returns the [segment](SEGMENT) pointer address in memory.
* [VARPTR$](VARPTR) *function* returns the string value of a numerical value in memory.
* [VARSEG](VARSEG) *function* returns the [segment](SEGMENT) address of a value in memory.
* [VIEW](VIEW) (graphics statement) sets up a graphic view port area of the [screen](SCREEN).
* [VIEW PRINT](VIEW_PRINT) *statement* sets up a text viewport area of the [screen](SCREEN).
 
## W
 
* [WAIT](WAIT) *statement* waits until a vertical retrace is started or a [screen](SCREEN) draw ends.
* [WEND](WEND) *statement* the bottom end of a [WHILE...WEND](WHILE_WEND) loop.
* [WHILE](WHILE) (condition) evaluates a [DO...LOOP](DO_LOOP) or [WHILE...WEND](WHILE_WEND) condition until it is False.
* [WHILE...WEND](WHILE_WEND) *statement* sets a recursive procedure loop that can only be exited using the [WHILE](WHILE) conditional argument.
* [WIDTH](WIDTH) *statement* sets the text column and row sizes in several [SCREEN](SCREEN) modes.
* [WINDOW](WINDOW) *statement* maps a window size different from the program's window size.
* [WRITE](WRITE) (screen I/O statement) prints variable values to the screen with commas separating each value.
* [WRITE (file statement)](WRITE_FILE) writes data to a file with each variable value separated by commas.
 
## X
 
* [XOR](XOR) (logic operator) is used to compare two numerical values bitwise.