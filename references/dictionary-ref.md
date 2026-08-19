# Jupiter Ace Forth - ROM Dictionary Reference (142 Words)

This reference contains the complete catalog of all 142 built-in words supplied in the 8 KB ROM of the Jupiter Ace microcomputer, as documented in Appendix C of the *Jupiter ACE - FORTH Programming* manual by Steven Vickers.

---

## Error Codes Reference

When Ace FORTH encounters a runtime or compilation error, it empties the data and return stacks, clears any incomplete dictionary definition, and prints `ERROR n` where `n` is one of the following:

| Code | Meaning | Common Causes |
| :---: | :--- | :--- |
| **1** | Out of memory | Data/return stack overflow or dictionary collision with memory top (`ERROR 1`). |
| **2** | Stack underflow | Attempting to drop or operate on more items than exist on the data stack. |
| **3** | BREAK key pressed | Interrupted execution via Shift+Space (or Space during `BEEP`/tape operations). |
| **4** | Compiling word used in interpret mode | Structural/compiling words (`IF`, `THEN`, `DO`, `;`, `DOES>`, `RUNS>`, `."`, etc.) called outside `: ... ;`. |
| **5** | Imbalanced structure | Mismatched control pairs (`IF` without `THEN`, `DO` without `LOOP`, nested structural imbalance). |
| **6** | Invalid word name | New word name is missing or 64+ characters long. |
| **7** | Invalid stack index | `PICK` or `ROLL` called with `n <= 0` or index beyond stack bounds. |
| **8** | Floating point overflow | Result of `F+`, `F-`, `F*`, or `F/` exceeds `9.99999E62` or division by zero (`0.`). |
| **9** | Screen print out of bounds | Calling `AT` or `PLOT` with parameters pointing inside or below input buffer area (lines >= 23 or y-coordinate out of 0..45 range). |
| **10** | Tape I/O error | Tape header mismatch, corrupt block, verification failure, or insufficient RAM to fit loaded file. |
| **11** | `REDEFINE` or `FORGET` error | Target word not found, target is in ROM/built-in, invalid dictionary position, or vocabulary mismatch. |
| **12** | Incomplete definition | Illegal operation attempted while definition is incomplete (e.g. returned to interpret mode via `[` without completing `;`). |
| **13** | Word not found / ROM word edit | Word cannot be found in context vocabulary, or user attempted to `LIST`/`EDIT` a ROM word. |
| **14** | Unlistable word | Word was not defined via `:`, `DEFINER`, or `COMPILER`. |

---

## Detailed ROM Dictionary Listing (Alphabetical)

### `!`
* **Stack**: `( n address -- )`
* **Description**: Stores 16-bit signed integer `n` at `address` (2 bytes, low byte first).

### `#`
* **Stack**: `( ud1 -- ud2 )`
* **Description**: Used inside `<# ... #>` formatted output. Divides unsigned 32-bit double integer `ud1` by `BASE`, holds remainder digit in pad, leaves quotient `ud2`.

### `#>`
* **Stack**: `( ud -- address n )`
* **Description**: Ends formatted output. Drops remaining double integer `ud` and returns string `address` and length `n` in pad ready for `TYPE`.

### `#S`
* **Stack**: `( ud -- 0 0 )`
* **Description**: Repeats `#` until double integer `ud` is zero. Generates at least one digit (even for 0).

### `*`
* **Stack**: `( n1 n2 -- prod )`
* **Description**: Multiplies two 16-bit signed integers `n1` and `n2`. Results outside -32768..32767 wrap around modulo 65536.

### `*/`
* **Stack**: `( n1 n2 n3 -- quot )`
* **Description**: Calculates `(n1 * n2) / n3` using a 32-bit intermediate product to preserve precision before division.

### `*/MOD`
* **Stack**: `( n1 n2 n3 -- rem quot )`
* **Description**: Calculates `(n1 * n2) / n3` using a 32-bit intermediate product, leaving remainder and quotient.

### `+`
* **Stack**: `( n1 n2 -- sum )`
* **Description**: Adds two 16-bit signed integers.

### `+LOOP` `[Compile-Only, Immediate]`
* **Stack**: `( n -- )`
* **Description**: Adds `n` to `DO` loop counter. If `n > 0`, loops back while counter < limit. If `n < 0`, loops back while counter >= limit.

### `,`
* **Stack**: `( n -- )`
* **Description**: Allots 2 bytes in dictionary at `HERE` and stores 16-bit integer `n`.

### `-`
* **Stack**: `( n1 n2 -- diff )`
* **Description**: Subtracts `n2` from `n1`.

### `.`
* **Stack**: `( n -- )`
* **Description**: Prints 16-bit signed integer `n` formatted in current `BASE`, followed by a space.

### `."` `[Compile-Only, Immediate]`
* **Stack**: `( -- )`
* **Description**: Compiles string literal enclosed by trailing `"` into definition. When executed, prints the string.

### `/`
* **Stack**: `( n1 n2 -- quot )`
* **Description**: Divides `n1` by `n2` (signed integer division, truncating towards zero).

### `/MOD`
* **Stack**: `( n1 n2 -- rem quot )`
* **Description**: Divides `n1` by `n2`, leaving signed remainder and quotient. Remainder has same sign as dividend `n1`.

### `:`
* **Stack**: `( -- )`
* **Description**: Starts compilation mode to define a new colon word. Expects name to follow in input buffer.

### `;` `[Compile-Only, Immediate]`
* **Stack**: `( -- )`
* **Description**: Terminates colon definition, `DEFINER` action, or `COMPILER` action, and returns to interpret mode.

### `<`
* **Stack**: `( n1 n2 -- flag )`
* **Description**: Returns 1 (true) if signed integer `n1 < n2`, otherwise 0 (false).

### `<#`
* **Stack**: `( -- )`
* **Description**: Initializes formatted numeric output conversion in pad workspace.

### `=`
* **Stack**: `( n1 n2 -- flag )`
* **Description**: Returns 1 (true) if `n1 = n2`, otherwise 0.

### `>`
* **Stack**: `( n1 n2 -- flag )`
* **Description**: Returns 1 (true) if signed integer `n1 > n2`, otherwise 0.

### `>R` `[Compile-Only]`
* **Stack**: `( n -- )`
* **Description**: Transfers top data stack value to return stack. Must be balanced by `R>` in same word.

### `?DUP`
* **Stack**: `( n -- n n | 0 )`
* **Description**: Duplicates top item only if it is non-zero.

### `@`
* **Stack**: `( address -- n )`
* **Description**: Fetches 16-bit signed integer `n` stored at `address`.

### `ABORT`
* **Stack**: `( -- )`
* **Description**: Clears data and return stacks, resets input buffer, erases any incomplete word definition, prints `ERROR` if `ERR_NO` < 128, and returns control to keyboard.

### `ABS`
* **Stack**: `( n -- |n| )`
* **Description**: Returns absolute value of 16-bit signed integer `n`.

### `ALLOT`
* **Stack**: `( n -- )`
* **Description**: Reserves `n` uninitialized bytes in dictionary by advancing dictionary pointer (`STKBOT`).

### `AND`
* **Stack**: `( n1 n2 -- n3 )`
* **Description**: Performs bitwise logical AND on two 16-bit values.

### `ASCII` `[Immediate]`
* **Stack**: `( -- char_code )`
* **Description**: Takes next character from input buffer. If interpreting, leaves ASCII code on stack. If compiling, compiles code as literal.

### `AT`
* **Stack**: `( line col -- )`
* **Description**: Sets text cursor print position (`line` 0..22, `col` 0..31). Triggers `ERROR 9` if line >= 23.

### `BASE`
* **Stack**: `( -- address )`
* **Description**: Returns address (15423) of 1-byte system variable storing number base (e.g. 2, 10, 16).

### `BEEP`
* **Stack**: `( pitch duration -- )`
* **Description**: Plays tone on internal speaker. `pitch` specifies 8µs period units; `duration` is in milliseconds.

### `BEGIN` `[Compile-Only, Immediate]`
* **Stack**: `( -- )`
* **Description**: Marks starting target for `UNTIL` or `WHILE ... REPEAT` loops.

### `BLOAD`
* **Stack**: `( addr maxlen -- )`
* **Description**: Loads binary byte file from cassette tape to `addr`. If `maxlen > 0` and tape file length > `maxlen`, raises `ERROR 10`. If `addr = 0`, loads to original saved address.

### `BSAVE`
* **Stack**: `( addr len -- )`
* **Description**: Saves `len` bytes from RAM starting at `addr` to cassette tape as a binary file.

### `BVERIFY`
* **Stack**: `( addr maxlen -- )`
* **Description**: Verifies cassette tape binary byte file against memory contents starting at `addr`.

### `C!`
* **Stack**: `( byte address -- )`
* **Description**: Stores 8-bit byte at `address`.

### `C,`
* **Stack**: `( byte -- )`
* **Description**: Allots 1 byte in dictionary at `HERE` and stores 8-bit value.

### `C@`
* **Stack**: `( address -- byte )`
* **Description**: Fetches 8-bit unsigned byte from `address`.

### `CALL`
* **Stack**: `( address -- )`
* **Description**: Executes Z80 machine code routine starting at `address`. Routine must end with `jp (iy)` (`253, 233`).

### `CLS`
* **Stack**: `( -- )`
* **Description**: Clears TV text screen (24 lines × 32 columns) and resets print position to (0,0).

### `COMPILER`
* **Stack**: `( n -- )`
* **Description**: Starts definition of custom compiling word with `n`-byte operand field (used with `RUNS>`).

### `CONSTANT`
* **Stack**: `( n -- )`
* **Description**: Creates constant definition named `name` with value `n`.

### `CONTEXT`
* **Stack**: `( -- address )`
* **Description**: System variable (15411) holding address of context vocabulary word PFA.

### `CONVERT`
* **Stack**: `( ud1 addr1 -- ud2 addr2 )`
* **Description**: Converts ASCII digit characters starting at `addr1 + 1` into 32-bit double integer accumulator `ud1`, returning accumulated value `ud2` and address `addr2` of first non-digit character.

### `CR`
* **Stack**: `( -- )`
* **Description**: Outputs carriage return to screen (moves print position to left margin of next line).

### `CREATE`
* **Stack**: `( -- )`
* **Description**: Creates dictionary header for `name`. When executed later, leaves parameter field address (PFA) on stack.

### `CURRENT`
* **Stack**: `( -- address )`
* **Description**: System variable (15409) holding address of current vocabulary word PFA.

### `D+`
* **Stack**: `( d1 d2 -- dsum )`
* **Description**: Adds two 32-bit signed double integers `d1` and `d2`.

### `D<`
* **Stack**: `( d1 d2 -- flag )`
* **Description**: Returns 1 if 32-bit signed double integer `d1 < d2`, else 0.

### `DECIMAL`
* **Stack**: `( -- )`
* **Description**: Sets system number base (`BASE`) to 10.

### `DEFINER`
* **Stack**: `( -- )`
* **Description**: Starts definition of custom defining word (used with `DOES>`).

### `DEFINITIONS`
* **Stack**: `( -- )`
* **Description**: Sets `CURRENT` vocabulary equal to `CONTEXT` vocabulary.

### `DNEGATE`
* **Stack**: `( d -- -d )`
* **Description**: Negates 32-bit signed double integer `d`.

### `DO` `[Compile-Only, Immediate]`
* **Stack**: `( limit start -- )`
* **Description**: Starts count loop executing from `start` up to `limit - 1`. Loop counter and limit are pushed to return stack.

### `DOES>` `[Compile-Only]`
* **Stack**: `( -- )`
* **Description**: Defines runtime action of custom defining word created with `DEFINER`. Pushes PFA of created word to stack.

### `DROP`
* **Stack**: `( n -- )`
* **Description**: Removes top item from data stack.

### `DUP`
* **Stack**: `( n -- n n )`
* **Description**: Duplicates top item on data stack.

### `EDIT`
* **Stack**: `( -- )`
* **Description**: Decompiles word specified in input buffer into input line editor for modification.

### `ELSE` `[Compile-Only, Immediate]`
* **Stack**: `( -- )`
* **Description**: False clause branch for `IF ... ELSE ... THEN`.

### `EMIT`
* **Stack**: `( char_code -- )`
* **Description**: Prints character corresponding to ASCII code on screen at current print position.

### `EXECUTE`
* **Stack**: `( compilation_address -- )`
* **Description**: Executes FORTH word whose compilation address (CFA) is on stack.

### `EXIT` `[Compile-Only]`
* **Stack**: `( -- )`
* **Description**: Exits current word definition immediately. Cannot be used inside `DO ... LOOP` or between `>R` and `R>`.

### `F*`
* **Stack**: `( f1 f2 -- fprod )`
* **Description**: Multiplies two 32-bit floating point numbers.

### `F+`
* **Stack**: `( f1 f2 -- fsum )`
* **Description**: Adds two 32-bit floating point numbers.

### `F-`
* **Stack**: `( f1 f2 -- fdiff )`
* **Description**: Subtracts floating point number `f2` from `f1`.

### `F.`
* **Stack**: `( f -- )`
* **Description**: Prints 32-bit floating point number `f` formatted with decimal point or scientific exponent.

### `F/`
* **Stack**: `( f1 f2 -- fquot )`
* **Description**: Divides floating point number `f1` by `f2`.

### `FAST`
* **Stack**: `( -- )`
* **Description**: Disables stack underflow, memory limit, and BREAK key checking for ~25% speedup.

### `FIND`
* **Stack**: `( -- cfa )`
* **Description**: Parses next word in input buffer and searches dictionary. Returns compilation address (CFA) or 0 if not found.

### `FNEGATE`
* **Stack**: `( f -- -f )`
* **Description**: Negates 32-bit floating point number `f`.

### `FORGET`
* **Stack**: `( -- )`
* **Description**: Removes target word and all words defined after it from current vocabulary.

### `FORTH`
* **Stack**: `( -- )`
* **Description**: Sets context vocabulary to standard root `FORTH` vocabulary.

### `HERE`
* **Stack**: `( -- address )`
* **Description**: Returns memory address of next available byte in dictionary (`15415 @`).

### `HOLD`
* **Stack**: `( char_code -- )`
* **Description**: Inserts character byte into formatted numeric output string in pad.

### `I` `[Compile-Only]`
* **Stack**: `( -- count )`
* **Description**: Returns current loop counter of innermost `DO ... LOOP`.

### `I'` `[Compile-Only]`
* **Stack**: `( -- limit )`
* **Description**: Returns loop limit of innermost `DO ... LOOP`.

### `IN`
* **Stack**: `( port_addr -- byte )`
* **Description**: Inputs byte from Z80 I/O port address.

### `INKEY`
* **Stack**: `( -- char_code )`
* **Description**: Scans keyboard. Returns ASCII code of key pressed, or 0 if no key is held down.

### `INT`
* **Stack**: `( f -- n )`
* **Description**: Converts 32-bit floating point number `f` to signed integer `n` by truncating fraction.

### `INVIS`
* **Stack**: `( -- )`
* **Description**: Suppresses copy-up of input line to top screen area and hides `OK` prompt.

### `J` `[Compile-Only]`
* **Stack**: `( -- count )`
* **Description**: Returns loop counter of second-innermost (outer) `DO ... LOOP`.

### `LEAVE` `[Compile-Only]`
* **Stack**: `( -- )`
* **Description**: Sets innermost `DO` loop counter equal to limit so loop exits on next `LOOP`/`+LOOP`.

### `LINE`
* **Stack**: `( -- )`
* **Description**: Interprets contents of input buffer as standard Ace FORTH line.

### `LIST`
* **Stack**: `( -- )`
* **Description**: Decompiles and lists definition of specified user word on TV screen.

### `LITERAL` `[Compile-Only, Immediate]`
* **Stack**: `( n -- )`
* **Description**: Compiles 16-bit integer `n` from stack into current definition as literal value.

### `LOAD`
* **Stack**: `( -- )`
* **Description**: Loads cassette dictionary file into RAM, appending words to dictionary.

### `LOOP` `[Compile-Only, Immediate]`
* **Stack**: `( -- )`
* **Description**: Increments `DO` loop counter by 1. Loops back while counter < limit.

### `MAX`
* **Stack**: `( n1 n2 -- max )`
* **Description**: Returns maximum of signed integers `n1` and `n2`.

### `MIN`
* **Stack**: `( n1 n2 -- min )`
* **Description**: Returns minimum of signed integers `n1` and `n2`.

### `MOD`
* **Stack**: `( n1 n2 -- rem )`
* **Description**: Returns remainder of `n1 / n2` with same sign as dividend `n1`.

### `NEGATE`
* **Stack**: `( n -- -n )`
* **Description**: Negates 16-bit signed integer `n`.

### `NUMBER`
* **Stack**: `( -- val cfa | 0 )`
* **Description**: Parses number from start of input buffer. If integer, leaves `n 4102`. If float, leaves `f 4181`. If invalid, leaves `0`.

### `OR`
* **Stack**: `( n1 n2 -- n3 )`
* **Description**: Performs bitwise logical OR.

### `OUT`
* **Stack**: `( byte port_addr -- )`
* **Description**: Outputs byte to Z80 I/O port address.

### `OVER`
* **Stack**: `( n1 n2 -- n1 n2 n1 )`
* **Description**: Copies second item on stack to top.

### `PAD`
* **Stack**: `( -- address )`
* **Description**: Returns base address (9985) of 254-byte scratchpad workspace RAM.

### `PICK`
* **Stack**: `( n -- n_nth )`
* **Description**: Copies n-th item down stack to top (`1 PICK` = `DUP`, `2 PICK` = `OVER`).

### `PLOT`
* **Stack**: `( x y mode -- )`
* **Description**: Plots quarter-square pixel at `(x,y)` (x: 0..63, y: 0..45). `mode`: 0=unplot/black, 1=plot/white, 2=move position only, 3=change/xor.

### `QUERY`
* **Stack**: `( -- )`
* **Description**: Clears input buffer and waits for user keyboard line entry ending with `ENTER`.

### `QUIT`
* **Stack**: `( -- )`
* **Description**: Clears return stack, empties input buffer, and returns control to direct command line state.

### `R>` `[Compile-Only]`
* **Stack**: `( -- n )`
* **Description**: Pops top item from return stack to data stack.

### `REDEFINE`
* **Stack**: `( -- )`
* **Description**: Overwrites dictionary entry named after `REDEFINE` with newest dictionary word, updating internal links.

### `REPEAT` `[Compile-Only, Immediate]`
* **Stack**: `( -- )`
* **Description**: Ends `BEGIN ... WHILE ... REPEAT` loop and branches back to `BEGIN`.

### `RETYPE`
* **Stack**: `( -- )`
* **Description**: Retains input buffer contents with edit cursor `?` allowing user line editing.

### `ROLL`
* **Stack**: `( n -- )`
* **Description**: Rotates top `n` stack items, moving n-th item to top (`2 ROLL` = `SWAP`, `3 ROLL` = `ROT`).

### `ROT`
* **Stack**: `( n1 n2 n3 -- n2 n3 n1 )`
* **Description**: Rotates top three items on stack.

### `RUNS>` `[Compile-Only]`
* **Stack**: `( -- )`
* **Description**: Defines runtime action of custom compiling word created with `COMPILER`. Stack receives operand field address.

### `SAVE`
* **Stack**: `( -- )`
* **Description**: Saves entire RAM user dictionary to cassette tape under specified string label.

### `SIGN`
* **Stack**: `( n -- )`
* **Description**: Inserts minus sign `-` into formatted numeric output string in pad if `n < 0`.

### `SLOW`
* **Stack**: `( -- )`
* **Description**: Enables standard error checking and BREAK key scanning.

### `SPACE`
* **Stack**: `( -- )`
* **Description**: Outputs a single space character to TV screen.

### `SPACES`
* **Stack**: `( n -- )`
* **Description**: Outputs `n` space characters to TV screen (if `n >= 1`).

### `SWAP`
* **Stack**: `( n1 n2 -- n2 n1 )`
* **Description**: Swaps top two stack items.

### `THEN` `[Compile-Only, Immediate]`
* **Stack**: `( -- )`
* **Description**: Marks exit junction point for `IF ... THEN` or `IF ... ELSE ... THEN`.

### `TYPE`
* **Stack**: `( address n -- )`
* **Description**: Outputs `n` ASCII characters stored in memory starting at `address` to screen.

### `U*`
* **Stack**: `( u1 u2 -- udprod )`
* **Description**: Multiplies two unsigned 16-bit integers `u1` and `u2`, leaving 32-bit unsigned double integer product `udprod`.

### `U.`
* **Stack**: `( u -- )`
* **Description**: Prints 16-bit unsigned integer `u` (0..65535) followed by space.

### `U/MOD`
* **Stack**: `( ud u -- rem quot )`
* **Description**: Divides unsigned 32-bit double integer `ud` by unsigned 16-bit integer `u`, leaving 16-bit remainder and quotient.

### `U<`
* **Stack**: `( u1 u2 -- flag )`
* **Description**: Returns 1 if 16-bit unsigned integer `u1 < u2`, else 0.

### `UFLOAT`
* **Stack**: `( u -- f )`
* **Description**: Converts unsigned integer `u` to 32-bit floating point number `f`.

### `UNTIL` `[Compile-Only, Immediate]`
* **Stack**: `( flag -- )`
* **Description**: Terminates `BEGIN ... UNTIL` loop. If `flag = 0`, loops back to `BEGIN`.

### `VARIABLE`
* **Stack**: `( n -- )`
* **Description**: Creates 2-byte variable definition named `name` initialized to initial value `n`.

### `VERIFY`
* **Stack**: `( -- )`
* **Description**: Verifies cassette tape dictionary file against current RAM dictionary.

### `VIS`
* **Stack**: `( -- )`
* **Description**: Restores input line copy-up to top screen and enables `OK` prompt.

### `VLIST`
* **Stack**: `( -- )`
* **Description**: Lists all words in context dictionary (including built-in ROM words) to screen.

### `VOCABULARY`
* **Stack**: `( -- )`
* **Description**: Creates a new vocabulary word definition.

### `WHILE` `[Compile-Only, Immediate]`
* **Stack**: `( flag -- )`
* **Description**: Used inside `BEGIN ... WHILE ... REPEAT`. If `flag = 0`, branches past `REPEAT`.

### `WORD`
* **Stack**: `( delimiter_char -- pad_addr )`
* **Description**: Parses text from input buffer up to `delimiter_char`, copies it to pad (starting at `9986`), stores string length at byte `9985`, and returns pad address `9985`.

### `XOR`
* **Stack**: `( n1 n2 -- n3 )`
* **Description**: Performs bitwise logical XOR.

### `[` `[Compile-Only, Immediate]`
* **Stack**: `( -- )`
* **Description**: Switches compiler state temporarily from compile mode back to interpret mode.

### `]`
* **Stack**: `( -- )`
* **Description**: Switches compiler state from interpret mode back to compile mode.

### `1+` / `1-`
* **Stack**: `( n -- n+1 / n-1 )`
* **Description**: Increments / decrements 16-bit integer by 1.

### `2+` / `2-`
* **Stack**: `( n -- n+2 / n-2 )`
* **Description**: Increments / decrements 16-bit integer by 2.

### `0=`
* **Stack**: `( n -- flag )`
* **Description**: Returns 1 if `n = 0`, else 0.

### `0<`
* **Stack**: `( n -- flag )`
* **Description**: Returns 1 if signed integer `n < 0`, else 0.

### `0>`
* **Stack**: `( n -- flag )`
* **Description**: Returns 1 if signed integer `n > 0`, else 0.

### `(` `[Compile-Only, Immediate]`
* **Stack**: `( -- )`
* **Description**: Starts inline comment. Ignores text up to closing parenthesis `)`. Requires space after `(`.
