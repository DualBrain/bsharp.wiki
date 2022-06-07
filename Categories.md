## Arrays and Data Storage
 
* [CLEAR](CLEAR) *statement* resets all variable values and array element values to 0 or null [strings](STRING) and closes all open files.
* [DIM](DIM) *statement* dimensions(sizes) a [static](STATIC) array and defines the type.
* [$DYNAMIC]($DYNAMIC) *metacommand* defines that all arrays are dynamic or changeable in size.
* [ERASE](ERASE) (array statement) clears a [static](STATIC) array of all values and totally removes a [dynamic](DYNAMIC) array.
* [LBOUND](LBOUND) *array function* returns the lowest valid index (lower boundary) of an [array](ARRAYS).
* [OPTION BASE](OPTION_BASE) *statement* sets the default starting index of an array to 0 or 1.
* [REDIM](REDIM) *statement* re-dimensions the number of elements in a [dynamic]($DYNAMIC)(resizeable) [array](ARRAYS) and defines the type.
* [SHARED](SHARED) *statement* designates variable values that can be shared with sub-procedures without using parameters.
* [STATIC](STATIC) *statement* defines a variable or list of variables that will retain their values after the sub-procedure is exited.
* [$STATIC]($STATIC) *metacommand* defines that all arrays are static or unchangeable in size.
* [SWAP](SWAP) *statement* trades the values of two numerical or string values or array elements.
* [UBOUND](UBOUND) *array function* returns the highest valid index (upper boundary) of an [array](ARRAYS).
 
See also: [Arrays](ARRAYS)
 
### Fixed Program DATA

* [DATA](DATA) *statement* creates a field of built-in program data values separated by commas.
* [READ](READ) *statement* reads the DATA from the data field sequentially.
* [RESTORE](RESTORE) *statement* sets the data pointer to the start of all DATA or a specified DATA field.
 
## Colors

* [CLS](CLS) *statement* clears the screen.
* [COLOR](COLOR) *statement* sets the current text color attribute.
* [INP](INP) *function* returns the RGB color intensity values from color port register &H3C9 for a specific attributes.
* [OUT](OUT) *statement* sets the color port access mode and sets the RGB color intensity values using &H3C9.
* [PALETTE](PALETTE) *statement* sets the Red, Green and Blue color attribute intensities using a RGB multiplier calculation.
* [PALETTE USING](PALETTE_USING) *statement* sets the color intensity settings using a designated [array](ARRAYS).
* [POINT](POINT) *function* returns a pixel coordinate color attribute.
* [PRESET](PRESET) *statement* sets a pixel coordinate to the background color or a color specified.
* [PSET](PSET) *statement* sets a pixel coordinate a specified color or uses the current color when not designated.
* [SCREEN](SCREEN) sets the screen mode of a program which may determine the number of colors available in legacy modes.

## Conditional Operators

* [AND (boolean)](AND_(boolean)) returns True if all of the arguments are True.
* [NOT](NOT) (boolean) returns the opposite condition of an argument.
* [OR (boolean)](OR_(boolean)) returns True if one of the arguments is True.
* [XOR (boolean)](XOR_(boolean)) returns True if only one of two arguments are True.

| Operation | Description                      |
|-----------|----------------------------------|
|  a = b    | a is equal to b                  |
|  a <> b   | a is not equal to b              |
|  a < b    | a is less than b                 |
|  a > b    | a is greater than b              |
|  a <= b   | a is less than or equal to b     |
|  a >= b   | a is greater than or equal to b  |

See also: [Logical Operations](Keyword_Reference_-_By_usage#Logical_Bitwise_Operations) and [Relational Operations](Relational_Operations).

## Definitions and Variable Types

* [COMMON](COMMON) *statement* shares common variable values with other Linked or [CHAINed](CHAIN) programs.
* [COMMON SHARED](COMMON_SHARED) *statement* shares common variable values with all sub-procedures and other Linked or CHAINed programs.
* [CONST](CONST) *statement* defines one or more named numeric or string shared values which can not change in a program.
* [DEFDBL](DEFDBL) *statement* defines undefined variable starting letters AS [DOUBLE](DOUBLE) variables instead of the [SINGLE](SINGLE) type default.
* [DEFINT](DEFINT) *statement* defines undefined variable starting letters AS [INTEGER](INTEGER) variables instead of the [SINGLE](SINGLE) type default.
* [DEFLNG](DEFLNG) *statement* defines undefined variable starting letters AS [LONG](LONG) variables instead of the [SINGLE](SINGLE) type default.}}
* [DEFSNG](DEFSNG) *statement* defines undefined variable starting letters AS [SINGLE](SINGLE) variables instead of the [SINGLE](SINGLE) type default.
* [DEFSTR](DEFSTR) *statement* defines undefined variable starting letters AS [STRING](STRING) variables instead of the [SINGLE](SINGLE) type default.
* [DIM](DIM) defines a variable or size a [static]($STATIC) array and can define the type of value it returns.
* [DOUBLE](DOUBLE) {# numerical [type](TYPE)) an 8 byte floating decimal variable type with numerical values up to 15 decimal places.
* [INTEGER](INTEGER) {% numerical [type](TYPE)) a two byte variable type with values from -32768 to 32767. [Unsigned](UNSIGNED) to 65535.
* [LONG](LONG) {& numerical [type](TYPE)) Integer values can be from -2147483648 to 2147483647. [_UNSIGNED](UNSIGNED) values to 4294967295.
* [OPTION BASE](OPTION_BASE) *statement* sets the default starting index of an [array](ARRAYS) to 0 or 1.
* [REDIM](REDIM) defines and sizes a [dynamic]($DYNAMIC)(changeable) array and can define the type of value returned.
* [SHARED](SHARED) *statement* designates variable values that can be shared with sub-procedures without using [SUB](SUB) parameters.
* [SINGLE](SINGLE) (! numerical [type](TYPE)) a 4 byte floating decimal variable type with numerical values up to 7 decimal places.
* [STATIC](STATIC) *statement* defines a variable or list of variables that will retain their values after the sub-procedure is exited.
* [STRING](STRING) ($ variable type) one byte text variable with [ASCII](ASCII) code values from 0 to 255.
* [TYPE](TYPE) *statement* defines variable types that can hold more than one variable type value of a fixed byte length.

## External Disk and API Calls

* [CHDIR](CHDIR) *statement* changes the program path to a new path.
* [COMMAND$](COMMAND) *function* returns command line parameters sent when a program is started.
* [ENVIRON](ENVIRON) *statement* temporarily sets an environmental key/pair value.
* [ENVIRON$](ENVIRON) *function* returns the environmental settings of the computer.
* [FILES](FILES) *statement* displays a specified list of files.
* [MKDIR](MKDIR) *statement* creates a new directory folder in the designated path.
* [NAME](NAME) *statement* renames a file.
* [RMDIR](RMDIR) *statement* removes an empty directory folder from the specified path.
* [SHELL](SHELL) *statement* performs a command line operation in DOS.
* codes sent by [END](END) or [SYSTEM](SYSTEM).

## Error Trapping

* [ERR](ERR) *function* returns the error code number of the last error to occur.
* [ERROR](ERROR) *statement* simulates a program error based on the error code number used.
* [ERL](ERL) *function* returns the closest line number before an error occurred if the program uses them.
* [ON ERROR](ON_ERROR) *statement* [GOTO](GOTO) sends the program to a line number or label when an error occurs. Use to avoid program errors.
* [RESUME](RESUME) *statement* error statement sends the program to the [NEXT](NEXT) code line or a designated line number or label .

## Event Trapping

* [OFF](OFF) turns event checking off and does not remember subsequent events.
* [ON](ON) turns event checking on.
* [ON ERROR](ON_ERROR) [GOTO](GOTO) (event statement) executes when a program error occurs
* [ON KEY(n)](ON_KEY) (event statement) executes when a keypress or keypress combination occurs.
* [ON TIMER(n)](ON_TIMER) (event statement) executes when a timed event occurs.
* [ON...GOSUB](ON_GOSUB) (event statement) branches to a line number or label according to a numerical ordered list of labels.
* [ON...GOTO](ON_GOTO) (event statement) branches to a line number or label according to a numerical ordered list of labels.
* [STOP](STOP) suspends event checking and remembers subsequent events that are executed when events are turned back on.
* [TIMER](TIMER) *function* returns the number of seconds past the previous midnite.
* [TIMER *statement*](TIMER) enables, turns off or stops timer event trapping.
* [WAIT](WAIT) *statement* normally used to delay program display execution during or after vertical retrace periods.

## File Input and Output

* [ACCESS](ACCESS_FILE) (clause) used in a networking [OPEN](OPEN_FILE) statement to allow READ or WRITE access to files.
* [APPEND](APPEND_FILE) (file mode) opens or creates a file that can be appended with data at the end.
* [BINARY](BINARY_FILE) (file mode) opens or creates a file that can be byte accessed using both [GET](GET_FILE) and [PUT](PUT_FILE).
* [BLOAD](BLOAD) *statement* opens a binary file and loads the contents to a specific array.
* [BSAVE](BSAVE) *statement* creates a binary file that holds the contents of a specified array.
* [CHDIR](CHDIR) *statement* changes the program path to a new path.
* [CLOSE](CLOSE) *statement* closes a specified file or all open files.
* [EOF](EOF) (file function) returns -1 when the end of a file has been read.
* [FIELD](FIELD) *statement* creates a [STRING](STRING) type definition for a random-access file buffer.
* [FILEATTR](FILEATTR) *function* can return a file's current file mode or DOS handle number.
* [FILES](FILES) *statement* displays a specified list of files.
* [FREEFILE](FREEFILE) (file function) returns a file access number that is currently not in use.
* [GET](GET_FILE) *file I/O statement* reads file data by byte or record positions.
* [INPUT (file mode)](INPUT_FILE) only [OPENs](OPEN) existing sequential files for program INPUT.
* [INPUT (file statement)](INPUT_FILE) reads sequential file data that was created using PRINT # or WRITE #.
* [INPUT$](INPUT_FILE) *function* reads a specific number of bytes from random or binary files.
* [KILL](KILL) *statement* deletes a specified file without asking for verification. Remove empty folders with [RMDIR](RMDIR).
* [LINE INPUT (file statement)](LINE_INPUT_FILE) reads an entire text row of printed sequential file data.
* [LOC](LOC) *function* finds the current file location or size of a [COM](COM) port receive buffer.
* [LOCK](LOCK) *statement* prevents access to a file.
* [LOF](LOF) (file function) returns the size of a file in bytes.
* [MKDIR](MKDIR) *statement* creates a new folder in the designated path.
* [NAME](NAME) *statement* renames a file [AS](AS) a new file name.
* [OPEN](OPEN_FILE) *file I/O statement* opens a specified file FOR an access mode with a set reference number.
* [OUTPUT](OUTPUT_FILE) (file mode) opens or creates a new file that holds no data.
* [PRINT (file statement)](PRINT_FILE) writes text and numerical data into a file.
* [PRINT USING (file statement)](PRINT_USING_FILE) writes template formatted text into a file.
* [PUT](PUT_FILE) *file I/O statement* writes data into a [RANDOM](RANDOM_FILE) or [BINARY](BINARY_FILE) file by byte or record position.
* [RANDOM](RANDOM_FILE) (file mode) opens or creates a file that can be accessed using both [GET](GET_FILE) and [PUT](PUT_FILE).
* [RESET](RESET) *statement* closes all files and writes the directory information to a diskette.
* [RMDIR](RMDIR) *statement* removes an empty folder from the specified path.
* [SEEK](SEEK) *function* returns the current read or write byte position in a file.
* [SEEK *statement*](SEEK) sets the current read or write byte position in a file.
* [UNLOCK](UNLOCK) *statement* unlocks access to a file.
* [WIDTH](WIDTH) *statement* sets the text width of a file.
* [WRITE (file statement)](WRITE_FILE) writes numerical and string data to a sequential file using comma separators.
 
## Text

* [PRINT](PRINT) *statement* prints numeric or [string](STRING) expressions to the program screen.
* [PRINT USING](PRINT_USING) *statement* prints template formatted numeric or string values to the program screen.
* [WRITE](WRITE) (screen I/O statement) writes a comma-separated list of values to the screen.

## Game Controller (Joystick)

* [ON STRIG(n)](ON_STRIG) (event statement) directs program flow upon a button press event of a game controller device.
* [STICK](STICK) *function* returns the directional axis coordinate values from 1 to 254 of game port (&H201) or USB controller devices.
* [STRIG](STRIG) *function* returns the True or False button press status of game port (&H201) or USB controller devices.
* [STRIG(n)](STRIG) *statement* enables, suspends or disables event trapping of STRIG button return values.

## Graphics and Imaging

* [CIRCLE](CIRCLE) *statement* is used in graphics SCREEN modes to create circles, arcs or ellipses.
* [CLS](CLS) *statement* clears a screen page or the program [SCREEN](SCREEN).
* [COLOR](COLOR) *statement* sets the current text color attribute.
* [DRAW](DRAW) *statement* uses a special type of [string](STRING) expression to draw lines on the screen.
* [GET (graphics statement)](GET_GRAPHICS) used to store a box area image of the screen into an [INTEGER](INTEGER) array.
* [LINE](LINE) *statement* used in graphic [SCREEN](SCREEN) modes to create lines or boxes.
* [PAINT](PAINT) *statement* used to color enclosed graphic objects with a designated fill color and border color.
* [PALETTE](PALETTE) *statement* can swap color settings, set colors to default or set the Red, Green, Blue color palette.
* [PALETTE USING](PALETTE_USING) *statement* sets all RGB screen color intensities using values from an array.
* [PCOPY](PCOPY) *statement* copies one source screen page to a destination page in memory.
* [PMAP](PMAP) *function* returns the physical or [WINDOW](WINDOW) view coordinates.
* [POINT](POINT) *function* returns the pixel [COLOR](COLOR) attribute.
* [PRESET](PRESET) *statement* sets a pixel coordinate to the background color or a designated color.
* [PSET](PSET) *statement* sets a pixel coordinate to the default color or designated color attribute.
* [PUT (graphics statement)](PUT_GRAPHICS) statement is used to place [GET_GRAPHICS](GET_GRAPHICS) saved or [BSAVEd](BSAVE) images stored in an array.
* [SCREEN](SCREEN) sets the screen mode of a program. No statement defaults the program to SCREEN 0 text only mode.
* [STEP](STEP) (relational statement) is used to step through FOR loop values or use relative graphical coordinates.
* [VIEW](VIEW) (graphics statement) creates a graphics view port area by defining the coordinate limits to be viewed.
* [WINDOW](WINDOW) *statement* defines the coordinate dimensions of the current graphics viewport.

## Keyboard

* [INKEY$](INKEY) *function* returns the [ASCII](ASCII) [string](STRING) character of a keypress.
* [INPUT](INPUT) *statement* requests a [STRING](STRING) or numerical keyboard entry from a program user.
* [INPUT$](INPUT) *function* used to get a set number of keypress characters or bytes from a file.
* [INP](INP) *function* returns a scan code value from keyboard register &H60(96) to determine key presses.
* [KEY n](KEY) (event statement) is used to assign a "softkey" string to a key and/or display them.
* [KEY(n)](KEY) (event statement) assigns, enables, disables or suspends event trapping of a keypress.
* [KEY LIST](KEY_LIST) *statement* lists the 12 Function key soft key string assignments going down left side of screen.
* [LINE INPUT](LINE_INPUT) *statement* requests a [STRING](STRING) keyboard entry from a program user.
* [ON KEY(n)](ON_KEY) (event statement) defines a line number or label to go to when a specified key is pressed.
* [SLEEP](SLEEP) *statement* pauses the program for a specified number of seconds or a until a key press.

## Libraries

* [BYVAL](BYVAL) *statement* used to pass a parameter's value with sub-procedures from a Library.
* [FUNCTION] *function* procedures

## Logical and Bitwise Operations

* [AND](AND) *operator* the bit is set when both bits are set.
* [EQV](EQV) *operator* the bit is set when both are set or both are not set.
* [IMP](IMP) *operator* the bit is set when both are set or both are unset or the second condition bit is set.
* [OR](OR) *operator* the bit is set when either bit is set.
* [NOT](NOT) *operator* the bit is set when a bit is not set and not set when a bit is set.
* [XOR](XOR) *operator* the bit is set when just one of the bits are set.

## Mathimatical Functions and Operations

* [+ addition operation](PLUS)
* [- subtraction or negation operation](MINUS)
* [* multiplication operation](STAR)
* [/ decimal point division operation](SLASH)
* [\ integer division operation](BACKSLASH)
* [^ exponential operation](HAT)
* [MOD integer remainder operation](MOD)

* [ABS](ABS) *function* returns the the positive value of a variable or literal numerical value.
* [ATN](ATN) *function* or arctangent returns the angle in radians of a numerical [tangent](TAN) value.
* [CDBL](CDBL) *function* closest double rounding function
* [CINT](CINT) *function* closest integer rounding function
* [CLNG](CLNG) *function* closest long integer rounding function
* [COS](COS) *function* cosine of a radian angle
* [CSNG](CSNG) *function* closest single rounding function
* [EXP](EXP) *function* returns the value of e to the power of the parameter used.
* [FIX](FIX) *function* rounds positive or negative values to integer values closer to 0
* [INT](INT) *function* rounds to lower integer value
* [LOG](LOG) *function* natural logarithm of a specified numerical value.
* [SIN](SIN) *function* sine of a radian angle.
* [SQR](SQR) *function* square root of a positive number.
* [TAN](TAN) *function* returns the ratio of [SINe](SIN) to [COSine](COS) or tangent value of an angle measured in radians.

## Memory Handling

* [DEF SEG](DEF_SEG) *statement* defines the segment address in memory.
* [PEEK](PEEK) *function* returns the value that is contained at a certain memory address offset.
* [POKE](POKE) *statement* sets the value of a specified memory address offset.
* [SADD](SADD) *function* returns the address of a STRING variable as an offset from the current data segment.
* [VARPTR](VARPTR) *function* returns an [INTEGER](INTEGER) value that is the offset pointer of the memory address within it's [segment](SEGMENT).
* [VARPTR$](VARPTR) *function* returns a STRING representation of a variable's memory address value
* [VARSEG](VARSEG) *function* returns an [INTEGER](INTEGER) value that is the [segment](SEGMENT) part of a variable or array memory address.

## Metacommands

* [$DYNAMIC](DYNAMIC) defines that all arrays are dynamic or changeable in size using [DIM](DIM) or [REDIM](REDIM).
* [$INCLUDE](INCLUDE) 'filename$' includes a text library file with procedures to be used in a program. Comment both sides of file name also.
* [$STATIC](STATIC) defines that all arrays are static or unchangeable in size using [DIM](DIM).
 
## Mouse

* [CALL ABSOLUTE](CALL_ABSOLUTE) *statement* used to access Interrupt vector &H33 to work with the mouse. Functions 0 to 3 implemented.
* [INTERRUPT](INTERRUPT) *statement* used to access Interrupt vector &H33 to work with the mouse. Functions 0 to 3 implemented.

## Numerical

* [ABS](ABS) *function* returns the the positive value of a variable or literal numerical value.
* [ASC](ASC) *function* returns the [ASCII](ASCII) code number of a certain [STRING](STRING) text character or a keyboard press.
* [_BIN$](BIN) *function* converts the [INTEGER](INTEGER) part of any value to binary [STRING](STRING) number value.
* [CDBL](CDBL) *function* converts a numerical value to the closest [DOUBLE](DOUBLE)-precision value.
* [CHR$](CHR) *function* returns the character associated with a certain [ASCII](ASCII) character code as a [STRING](STRING).
* [CINT](CINT) *function* returns the closest [INTEGER](INTEGER) value of a number.
* [CLEAR](CLEAR) *statement* clears all variable values to 0 or null [strings](STRING) and closes all open files.
* [CLNG](CLNG) *function* rounds decimal point numbers up or down to the nearest [LONG](LONG) integer value.
* [CSNG](CSNG) *function* converts a numerical value to the closest [SINGLE](SINGLE)-precision number.
* [CVD](CVD) *function* converts [STRING](STRING) values to [DOUBLE](DOUBLE) numerical values.
* [CVDMBF](CVDMBF) *function* converts a 8-byte Microsoft Binary format [string](STRING) value to a [DOUBLE](DOUBLE) precision number.
* [CVI](CVI) *function* converts 2 byte STRING values to [INTEGER](INTEGER) numerical values.
* [CVL](CVL) *function* converts 4 byte STRING values to [LONG](LONG) numerical values.
* [CVS](CVS) *function* converts 4 byte STRING values to [SINGLE](SINGLE) numerical values.
* [CVSMBF](CVSMBF) *function* converts a 4-byte Microsoft Binary format [string](STRING) value to a [SINGLE](SINGLE)-precision number.
* [DIM](DIM) *statement* used to declare a variable type or dimension a [STATIC](STATIC) array.
* [ERASE](ERASE) (array statement) clears a [STATIC](STATIC) array of all values and totally removes a [$DYNAMIC](DYNAMIC) array.
* [HEX$](HEX) *function* converts the [INTEGER](INTEGER) part of any value to hexadecimal [STRING](STRING) number value.
* [INT](INT) *function* rounds a numeric value down to the next whole number or [INTEGER](INTEGER) value.
* [LEN](LEN) *function* returns the byte size of strings or numerical variables.
* [OCT$](OCT) *function* converts the [INTEGER](INTEGER) part of any value to octal [STRING](STRING) number value.
* [RANDOMIZE](RANDOMIZE) *statement* seeds the [RND](RND) random number generation sequence.
* [REDIM](REDIM) *statement* re-dimensions the number of elements in a [dynamic](DYNAMIC)(resizeable) [array](ARRAYS).
* [RND](RND) *function* returns a randomly generated number from 0 to .9999999
* [SGN](SGN) *function* returns the sign as -1 for negative, zero for 0 and 1 for positive numerical values.
* [STR$](STR) *function* converts a numerical value to a [STRING](STRING) value.
* [SWAP](SWAP) *statement* trades the values of two numerical types or [strings](STRING).
* [VAL](VAL) *function* converts number [strings](STRING) into numerical values until it runs into a non-numeric character.

## Port Input and Ouput (COM / LPT)

* [COM(n)](COM) *statement* used in an OPEN COM statement to open "COM1" or "COM2".
 
* [GET](GET_FILE) *file I/O statement* reads port data data by byte or record positions.
* [LOC](LOC) *function* finds the current file location or size of a [COM](COM) port receive buffer.
 
* [ON COM(n)](ON_COM) *event statement* branches to a line number or label when there is a value in the serial port specified.
* [OPEN COM](OPEN_COM) *statement* opens a computer serial COMmunications port.
* [OUT](OUT) *statement* sends values to register or port hardware addresses (emulated - limited access).
 
* [PRINT (file statement)](PRINT_FILE) writes text and numerical data to a port transmit buffer.
* [PUT](PUT_FILE) *file I/O statement* writes data into a [RANDOM](RANDOM_FILE) or [BINARY](BINARY_FILE) port by byte or record position.
 
## Print Formatting

* [LPRINT USING](LPRINT_USING) *statement* prints template formatted [STRING](STRING) text to an LPT or USB printer page.
* [PRINT USING](PRINT_USING) *statement* prints template formatted [STRING](STRING) text to the screen.
* [PRINT USING (file statement)](PRINT_USING_FILE) prints template formatted [STRING](STRING) text to a text file.

## Printer Output (LPT)

* [LPOS](LPOS) *function* returns the current parallel(LPT) printer head position.
* [LPRINT](LPRINT) *statement* prints text to an LPT or USB printer page.
* [LPRINT USING](LPRINT_USING) *statement* prints template formatted [STRING](STRING) text to an LPT or USB printer page.

## Program Flow and Loops

* [CALL](CALL) *statement* sends code execution to a subroutine procedure in a program.
* [CASE](CASE) ([SELECT CASE](SELECT_CASE) statement) used within a SELECT CASE block to specify a conditional value of the compared variable.
* [CASE ELSE](CASE_ELSE) ([SELECT CASE](SELECT_CASE) statement) used in a SELECT CASE block to specify an alternative to other CASE values.
* [CASE IS](CASE_IS) ([SELECT CASE](SELECT_CASE) statement) used within a SELECT CASE block to specify a conditional value of the compared variable.
* [DO...LOOP](DO_LOOP) (loop statement) used in programs to repeat code or return to the start of a procedure.
* [ELSE](ELSE) *statement* used in [IF...THEN](IF_THEN) statements to offer an alternative to other conditional statements.
* [ELSEIF](ELSEIF) *statement* used in [IF...THEN](IF_THEN) block statements to offer an alternative conditional statement.
* [END](END) *statement* ENDs a conditional block statement, a sub-procedure or ends the program with "Press any key..."
* [END IF](END_IF) (IF statement end) ENDs an IF statement block.
* [ERROR](ERROR) (error statement) used to simulate an error in a program.
* [EXIT](EXIT) *statement* exits a loop, function or sub-procedure early.
* [FOR...NEXT](FOR_NEXT) *statement* a counter loop procedure that repeats code a specified number of times.
* [GOSUB](GOSUB) *statement* send the program to a designated line label procedure in the main module or a [SUB](SUB) procedure.
* [GOTO](GOTO) *statement* sends the program to a designated line number or label.
* [IF...THEN](IF_THEN) *statement* a conditional flow statement or block of statements.
* [LOOP](LOOP) end of a [DO...LOOP](DO_LOOP) procedure that repeats code until or while a condition is true.
* [RESUME](RESUME) (error statement) an error statement that can return the program to the NEXT code line or a specific line number.
* [RETURN](RETURN) *statement* a sub-procedure statement that returns the program to the code immediately after the procedure call.
* [RUN](RUN) *statement* clears and restarts the program currently in memory or executes another specified program.
* [SELECT CASE](SELECT_CASE) *statement* determines the program flow by comparing the value of a variable to specific values.
* [SHELL](SHELL) (DOS statement) directly accesses the Operating System's command line procedures.
* [SLEEP](SLEEP) *statement* stops program progression for a specific number of seconds or until a keypress is made.
* [STEP](STEP) (relational statement) is used to step through FOR loop values or use relative graphical coordinates.
* [STOP](STOP) *statement* is used when troubleshooting a program to stop the program at a specified code line.
* [SYSTEM](SYSTEM) *statement* immediately exits a program and closes the program window.
* [UNTIL](UNTIL) (conditional statement) continues a DO LOOP procedure until a condition is true.
* [WHILE](WHILE) *statement* continues a DO LOOP procedure while a condition is true.
* [WHILE...WEND](WHILE_WEND) *statement* a loop procedure that repeats code while a condition is true.

## Sound and Music

* [BEEP](BEEP) *statement* makes a beep sound when called or CHR$(7) is printed.
* [PLAY](PLAY) (music statement) uses a custom string statement to play musical notes.
* [SOUND](SOUND) *statement* creates sounds of a specified frequency for a set duration.

## Strings

* [ASC *statement*](ASC) allows a program to change a character at any position of a predefined STRING.
* [HEX$](HEX) *function* returns the base 16 hexadecimal representation of an [INTEGER](INTEGER) value as a [STRING](STRING).
* [INSTR](INSTR) *function* searches for the first occurance of a search STRING within a string and returns the position.
* [LCASE$](LCASE) *function* changes the uppercase letters of a STRING to lowercase.
* [LEFT$](LEFT) *function* returns a part of a STRING from the start a designated number of character places.
* [LEN](LEN) *function* returns the number of bytes or characters in a [STRING](STRING) value.
* [LSET](LSET) *statement* left-justifies a fixed length string expression based on the size of the STRING.
* [LTRIM$](LTRIM) *function* returns a string with all leading spaces removed.
* [MID$ *statement*](MID) returns a portion of a string from the start position a designated number of characters.
* [MKD$](MKD) *function* converts a [DOUBLE](DOUBLE) numerical value into an 8 byte [ASCII](ASCII) [STRING](STRING) value.
* [MKDMBF$](MKDMBF) *function* converts a double-precision number to a string containing a value in Microsoft Binary format.
* [MKI$](MKI) *function* converts a numerical [INTEGER](INTEGER) value to a 2 byte [ASCII](ASCII) string value.
* [MKL$](MKL) *function* converts a numerical [LONG](LONG) value to a 4 byte [ASCII](ASCII) string value.
* [MKS$](MKS) *function* converts a numerical [SINGLE](SINGLE) value to a 4 byte [ASCII](ASCII) string value.
* [MKSMBF$](MKSMBF) *function* converts a single-precision number to a string containing a value in Microsoft Binary format.}}
* [OCT$](OCT) *function* returns the base 8 Octal representation of an INTEGER value.
* [RIGHT$](RIGHT) *function* returns a set number of characters in a STRING variable starting from the end.
* [RSET](RSET) *statement* right-justifies a string according to length of the string expression.
* [RTRIM$](RTRIM) *function* returns a string with all of the spaces removed at the right end of a string.
* [SPACE$](SPACE) *function* returns a STRING consisting of a number of space characters.
* [STR$](STR) *function* converts a numerical value to a [STRING](STRING).
* [STRING](STRING) ($ variable type) one byte text variable with [ASCII](ASCII) code values from 0 to 255.
* [STRING$](STRING) *function* returns a STRING consisting of a single character repeated a set number of times.
* [SWAP](SWAP) *statement* used to exchange two string variable or array element values.
* [UCASE$](UCASE) *function* returns a string with all letters as uppercase.
* [VAL](VAL) *function* converts a string number value to a numerical value.

## Subroutine and Functions

* [CALL](CALL) *statement* sends code execution to a [SUB](SUB) procedure in a program. Parameter brackets are required when used.
* [CALL ABSOLUTE](CALL_ABSOLUTE) *statement* used to access Interrupts on the computer or execute assembly type procedures.
* [CHAIN](CHAIN) *statement* changes seamlessly from one program module to another.
* [DECLARE](DECLARE) used to tell that a [SUB](SUB) or [FUNCTION](FUNCTION) is created to be used in the program.
* [END](END) *statement* ends a [SUB](SUB) or [FUNCTION](FUNCTION) *function* procedure.
* [EXIT](EXIT) *statement* exits a [SUB](SUB) or [FUNCTION](FUNCTION) *function* procedure early.
* [FUNCTION] *statement* a procedure that holds ONE return value in the function's name which is a variable type.
* [GOSUB](GOSUB) *statement* sends the program to a sub program that uses a line number or label.
* [$INCLUDE]($INCLUDE) *metacommand* used to insert a source code text file into your program at the point of the insertion.
* [INTERRUPT](INTERRUPT) *statement* a built in assembly routine for accessing computer information registers.
* [RETURN](RETURN) *statement* used in GOSUB procedures to return to the original call code line.
* [RUN](RUN) *statement* flow statement that clears and restarts the program currently in memory or executes another specified program.
* [SHARED](SHARED) *statement* defines a variable or list of variables as shared with the main program module.}}
* [SHELL](SHELL) *statement* allows a program to use OS command lines.
* [STATIC](STATIC) *statement* defines a variable or list of variables that will retain their values after the sub-procedure is exited.
* [SUB](SUB) *statement* procedures are programs within programs that can return multiple calculations.

## Text (Screen)

* [CHR$](CHR) *function* returns the text character associated with a certain [ASCII](ASCII) character code as a one byte [STRING](STRING).
* [CLS](CLS) *statement* clears a screen page or the program [SCREEN](SCREEN).
* [COLOR](COLOR) *statement* used to change the color of the text and background in some legacy screen modes.
* [CSRLIN](CSRLIN) *function* returns the current print cursor row position on the screen.
* [INPUT](INPUT) *statement* requests a [STRING](STRING) or numerical keyboard entry from a program user.
* [KEY LIST](KEY_LIST) *statement* vertically lists all the [ON KEY(n)](ON_KEY) softkey strings associated with each function key F1 to F12.
* [LINE INPUT](LINE_INPUT) *statement* requests a [STRING](STRING) keyboard entry from a program user.
* [LOCATE](LOCATE) *statement* locates the screen text row and column positions for a [PRINT](PRINT) or [INPUT](INPUT) procedure.
* [POS](POS) *function* returns the current print cursor column position.
* [PRINT](PRINT) *statement* prints numeric or [string](STRING) expressions to the program screen.
* [PRINT USING](PRINT_USING) *statement* prints template formatted numeric or string values to the program screen.
* [SCREEN](SCREEN) *statement* sets the screen mode of a program. No statement defaults the program to SCREEN 0 text mode.
* [SCREEN *function*](SCREEN) returns the [ASCII](ASCII) code of a text character or the color attribute at a set text location on the screen.
* [SPACE$](SPACE) *function* returns a [string](STRING) consisting of a number of space characters.
* [SPC](SPC) *function* used in [PRINT](PRINT) and [LPRINT](LPRINT) statements to print or output a number of space characters.
* [STR$](STR) *function* returns the [STRING](STRING) representation of a numerical value.
* [STRING$](STRING)*function* returns a [STRING](STRING) consisting of a single character repeated a set number of times.
* [TAB](TAB) *function* used in [PRINT](PRINT) and [LPRINT](LPRINT) statements to move to a specified text column position.
* [VIEW PRINT](VIEW_PRINT) *statement* defines the boundaries of a text viewport [PRINT](PRINT) area.
* [WIDTH](WIDTH) *statement* changes the text dimensions of certain [SCREEN](SCREEN) modes or printer page widths
* [WRITE](WRITE) *screen I/O statement* writes a comma-separated list of values to the screen.

## Time, Date and Timer

* [DATE$](DATE) *function* returns the present computer date in a mm-dd-yyyy [string](STRING) format
* [INKEY$](INKEY) *function* can be used in a loop to wait for a keypress or a [Ctrl] + letter key combination.
* [INPUT](INPUT) *statement* can be used to wait for an [Enter] key press or a text or numerical menu entry.
* [INPUT$](INPUT) *function* can be used to wait for a key press or a fixed length text entry.
* [ON KEY(n)](ON_KEY) (event statement) executes when a keypress or keypress combination occurs.
* [ON TIMER(n)](ON_TIMER) (event statement) executes when a timed event occurs.
* [SLEEP](SLEEP) *statement* pauses the program for a specified number of seconds or a until a key press is made.
* [TIME$](TIME) *function* returns the present computer time in a hh:mm:ss 24 hour [string](STRING) format
* [TIMER](TIMER) *function* returns the number of seconds past the previous midnite.
* [TIMER *statement*](TIMER) enables, turns off or stops timer event trapping.
* [WAIT](WAIT) *statement* normally used to delay program display execution during or after vertical retrace periods.
 
## Window and Desktop
 
* [SCREEN](SCREEN) sets the screen mode of a program. No statement defaults the program to SCREEN 0 text mode.