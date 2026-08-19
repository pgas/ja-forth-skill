---
name: jupiter-ace-forth
description: Expert reference and programming skill for Jupiter Ace Forth, covering the 142 built-in ROM words, syntax, memory maps, system variables, custom compiling/defining words (DEFINER/COMPILER), floating point, and standard Forth compatibility.
---

# Jupiter Ace Forth Language Skill

This skill provides a comprehensive technical guide and reference for programming the **Jupiter Ace**, a Z80-based microcomputer (1982) running **Ace FORTH** (a FORTH-79 derivative written by Steven Vickers).

---

## 1. Core Language & Architecture Overview

* **Hardware Target**: Z80A CPU @ 3.25 MHz, 8 KB ROM (containing interpreter, compiler, decompiler, editor, and 142 ROM words), 3 KB RAM base (expandable up to 64 KB).
* **Display Layout**: 32 columns × 24 lines text screen (lines 0–22 user screen, line 23 input buffer / status line). Screen pixel grid is 64 × 48 (plots on y = 0..45; bottom 2 rows reserved for input buffer).
* **Case Sensitivity**: Case insensitive. `vlist`, `VLIST`, and `Vlist` refer to the same word.
* **Separators**: Words and numbers must be separated by one or more spaces or carriage returns.
* **Execution & Buffering**: Typing goes to the input buffer at the bottom of the screen. Pressing `ENTER` interprets or compiles the line word by word.
* **Decompilation & Editing**: Ace FORTH stores definitions in binary form but decompiles them on the fly for `LIST` and `EDIT`.
* **Number Formats**:
  * **Single-precision Integers**: 16-bit signed (`-32768` to `32767`, twos-complement).
  * **Unsigned Integers**: 16-bit unsigned (`0` to `65535`).
  * **Double-precision Integers**: 32-bit signed (`-2147483648` to `2147483647`).
  * **Floating Point**: 32-bit (4 bytes: 3-byte BCD mantissa + 1-byte offset exponent/sign). Expressed with decimal points (e.g., `2.1`, `11.`) or scientific notation (`1.2E3`, `2.1E-3`). Must use floating-point operators (`F+`, `F-`, `F*`, `F/`, `F.`, `FNEGATE`, `INT`, `UFLOAT`).
* **Strict ROM Word & Hardware Constraints**:
  * **Line Length Limit (Max 32-40 Chars per Line)**: Individual source code lines sent interactively or via spooling MUST NOT exceed **32-40 characters** (the Jupiter Ace input buffer on screen line 23 has a 64-byte max capacity). Lines exceeding this limit get truncated by the line editor, dropping structural delimiters (`THEN`, `;`, `"`) and triggering **`ERROR 4` (Compiling word in interpret mode)** or **`ERROR 5`**. Large colon definitions MUST be factored into short helper words and formatted across short lines.
  * **Top-Level Comments `(` (Compile-Only)**: In Ace FORTH ROM, `(` is marked `[Compile-Only, Immediate]`. Executing `( comment )` at top-level interpret mode (outside `: ... ;`) raises **`ERROR 4`**. Top-level comments must be omitted or stripped during spooling outside colon definitions.
  * **`VARIABLE` Initial Stack Value `( n -- )`**: In Ace FORTH, `VARIABLE name` takes an initial value off the stack `( n -- )` (e.g. `0 VARIABLE SEED`). Executing `VARIABLE` on an empty stack triggers **`ERROR 2` (Data Stack Underflow)**.
  * **Built-in `C,` Primitive**: `C,` is ALREADY built into the 8 KB ROM (Word #60). Never define `: C,` with a colon definition (triggers `ERROR 5` for redefinition). Use the built-in `C,` or `REDEFINE C,` if overriding.
  * **Missing Comparisons**: Ace FORTH ROM ONLY has `=`, `<`, `>`, `0=`, `0<`, `0>`, `U<`, `D<`. Operators such as `<=`, `>=`, `0<=`, `0>=`, `<>`, `0<>` DO NOT exist in ROM. Any Ace FORTH code requiring them MUST explicitly define them first (e.g., `: <= > 0= ;`, `: >= < 0= ;`, `: 0<= 0 > 0= ;`, `: 0>= 0 < 0= ;`).
  * **Stack Discipline**: Always maintain stack balance; chain evaluations require duplicating elements (`DUP`) for each comparison or using local variable emulation to prevent `ERROR 3` (Data Stack Underflow).

---

## 2. Master Categorized Word Index (142 Built-in ROM Words)

### Data Stack Operations
| Word | Stack Effect | Description |
| :--- | :--- | :--- |
| `DUP` | `( n -- n n )` | Duplicate top stack entry |
| `DROP` | `( n -- )` | Remove top stack entry |
| `SWAP` | `( n1 n2 -- n2 n1 )` | Swap top two stack entries |
| `OVER` | `( n1 n2 -- n1 n2 n1 )` | Copy second stack entry to top |
| `ROT` | `( n1 n2 n3 -- n2 n3 n1 )` | Rotate top three entries |
| `PICK` | `( n -- n_nth )` | Copy n-th item down stack to top |
| `ROLL` | `( n -- )` | Rotate top n items, bringing n-th to top |
| `?DUP` | `( n -- n n \| 0 )` | Duplicate top item if non-zero |

### Return Stack Operations
| Word | Stack Effect | Description |
| :--- | :--- | :--- |
| `>R` | `( n -- )` | Move top data stack item to return stack |
| `R>` | `( -- n )` | Move top return stack item to data stack |

### Integer Arithmetic
| Word | Stack Effect | Description |
| :--- | :--- | :--- |
| `+` | `( n1 n2 -- sum )` | Add n1 and n2 |
| `-` | `( n1 n2 -- diff )` | Subtract n2 from n1 |
| `*` | `( n1 n2 -- prod )` | Multiply n1 and n2 |
| `/` | `( n1 n2 -- quot )` | Divide n1 by n2 (truncating) |
| `MOD` | `( n1 n2 -- rem )` | Modulo / remainder of n1 / n2 |
| `/MOD` | `( n1 n2 -- rem quot )` | Divide n1 by n2, leave remainder & quotient |
| `*/` | `( n1 n2 n3 -- quot )` | `(n1 * n2) / n3` with 32-bit intermediate product |
| `*/MOD` | `( n1 n2 n3 -- rem quot )` | `(n1 * n2) / n3` with 32-bit intermediate, leaves remainder & quotient |
| `NEGATE` | `( n -- -n )` | Negate integer |
| `ABS` | `( n -- \|n\| )` | Absolute value |
| `MAX` | `( n1 n2 -- max )` | Maximum of n1 and n2 |
| `MIN` | `( n1 n2 -- min )` | Minimum of n1 and n2 |
| `1+` / `1-` | `( n -- n+1 / n-1 )` | Increment / decrement by 1 |
| `2+` / `2-` | `( n -- n+2 / n-2 )` | Increment / decrement by 2 |

### Double-Length Arithmetic
| Word | Stack Effect | Description |
| :--- | :--- | :--- |
| `D+` | `( d1 d2 -- dsum )` | Add two 32-bit double integers |
| `D<` | `( d1 d2 -- flag )` | Compare 32-bit signed double integers (1 if d1 < d2) |
| `DNEGATE` | `( d -- -d )` | Negate 32-bit double integer |
| `U*` | `( u1 u2 -- udprod )` | Unsigned 16×16 bit multiply returning 32-bit product |
| `U/MOD` | `( ud u -- rem quot )` | Unsigned 32-bit dividend divided by 16-bit divisor |

### Floating Point Arithmetic
| Word | Stack Effect | Description |
| :--- | :--- | :--- |
| `F+` | `( f1 f2 -- fsum )` | Add two floating point numbers |
| `F-` | `( f1 f2 -- fdiff )` | Subtract f2 from f1 |
| `F*` | `( f1 f2 -- fprod )` | Multiply two floating point numbers |
| `F/` | `( f1 f2 -- fquot )` | Divide f1 by f2 |
| `F.` | `( f -- )` | Print floating point number |
| `FNEGATE` | `( f -- -f )` | Negate floating point number |
| `INT` | `( f -- n )` | Truncate floating point to signed integer |
| `UFLOAT` | `( u -- f )` | Convert unsigned integer to floating point |

### Comparison & Boolean Logic
| Word | Stack Effect | Description |
| :--- | :--- | :--- |
| `=` | `( n1 n2 -- flag )` | True (1) if n1 = n2, else false (0) |
| `<` | `( n1 n2 -- flag )` | True (1) if n1 < n2 |
| `>` | `( n1 n2 -- flag )` | True (1) if n1 > n2 |
| `0=` | `( n -- flag )` | True (1) if n = 0 |
| `0<` | `( n -- flag )` | True (1) if n < 0 |
| `0>` | `( n -- flag )` | True (1) if n > 0 |
| `U<` | `( u1 u2 -- flag )` | Unsigned comparison (true if u1 < u2) |
| `AND` | `( n1 n2 -- n3 )` | Bitwise / logical AND |
| `OR` | `( n1 n2 -- n3 )` | Bitwise / logical OR |
| `XOR` | `( n1 n2 -- n3 )` | Bitwise / logical XOR |

### Control Flow (Compile-Only / Immediate)
| Structural Pattern | Description |
| :--- | :--- |
| `IF ... THEN` | Conditional execution (branches if flag = 0) |
| `IF ... ELSE ... THEN` | Two-way conditional branch |
| `BEGIN ... UNTIL` | Loop until flag on stack is non-zero (true) |
| `BEGIN ... WHILE ... REPEAT` | Loop while condition at `WHILE` is non-zero |
| `DO ... LOOP` | Counter loop from `start` to `limit-1` |
| `DO ... +LOOP` | Counter loop with variable step on stack |
| `I` / `I'` / `J` | Loop counter / loop limit / outer loop counter |
| `LEAVE` | Force loop termination on next `LOOP`/`+LOOP` check |
| `EXIT` | Exit current word immediately |

### Definition & Compiler Tools
| Word | Description |
| :--- | :--- |
| `:` ... `;` | Define new colon word |
| `CREATE name` | Create dictionary entry leaving parameter field address (PFA) |
| `CONSTANT name` | `( n -- )` Create constant word returning value `n` |
| `VARIABLE name` | `( n -- )` Create 2-byte variable word initialized to `n` |
| `,` | `( n -- )` Enclose 2-byte integer into dictionary at `HERE` |
| `C,` | `( b -- )` Enclose 1-byte value into dictionary at `HERE` |
| `ALLOT` | `( n -- )` Reserve n bytes in dictionary |
| `IMMEDIATE` | Mark newest definition as immediate (executes during compile mode) |
| `DEFINER ... DOES>` | Define custom defining word |
| `n COMPILER ... RUNS>` | Define custom compiling word with `n`-byte operand field |
| `REDEFINE name` | Overwrite old definition of `name` with newest word in dictionary |
| `FORGET name` | Remove `name` and all subsequent definitions from dictionary |

### Memory & System Operations
| Category | Words |
| :--- | :--- |
| **Memory Fetch/Store** | `@` `(addr--n)`, `!` `(n addr--)`, `C@` `(addr--b)`, `C!` `(b addr--)` |
| **Z80 Machine Code / Hardware** | `CALL` `(addr--)`, `IN` `(port--b)`, `OUT` `(b port--)`, `FAST`, `SLOW` |
| **Formatted Output** | `<#`, `#`, `#S`, `HOLD`, `SIGN`, `#>` |
| **Tape I/O** | `SAVE`, `VERIFY`, `LOAD`, `BSAVE`, `BVERIFY`, `BLOAD` |
| **Graphics & Text Screen** | `CLS`, `AT`, `EMIT`, `TYPE`, `SPACE`, `SPACES`, `CR`, `."`, `PLOT`, `INVIS`, `VIS` |
| **Keyboard & Buffer Parsing** | `INKEY`, `QUERY`, `RETYPE`, `LINE`, `NUMBER`, `FIND`, `WORD`, `PAD`, `ASCII`, `EXECUTE`, `QUIT`, `ABORT` |
| **Sound** | `BEEP` `(pitch_period_8us duration_ms -- )` |
| **Vocabularies** | `VOCABULARY`, `DEFINITIONS`, `CONTEXT`, `CURRENT`, `FORTH`, `VLIST`, `LIST`, `EDIT`, `HERE` |

---

## 3. Jupiter Ace Memory Map & System Variables

| Address (Hex / Dec) | Description |
| :--- | :--- |
| `0000 - 1FFF` (0 - 8191) | 8 KB ROM (System kernel & 142 built-in words) |
| `2000 - 23FF` (8192 - 9215) | Video RAM (Front Door - display update priority) |
| `2400 - 26FF` (9216 - 9983) | Video RAM (Back Door - screen buffer) |
| `2700` (9984) | RAM Byte 0 marker |
| `2701 - 27FF` (9985 - 10239) | Pad workspace (254 bytes, `PAD` = 9985) |
| `2C00 - 2FFF` (11264 - 12287) | User Character Set RAM (128 char definitions, 8 bytes/char) |
| `3C00 - 3C3F` (15360 - 15423) | System Variables (RAM) |
| `3C40 - 3FFF` (15424 - 16383) | Dictionary RAM, Data Stack (grows up), Return Stack (grows down from 16383) |

### Key System Variables
| Address | Name | Size | Description |
| :--- | :--- | :--- | :--- |
| `15423` (`3C3F`) | `BASE` | 1 byte | System number base (e.g. 2, 10, 16). Accessible via `BASE C@` / `BASE C!` |
| `15403` (`3C2B`) | `FRAMES` | 4 bytes | 50Hz frame counter (double integer time) |
| `15388` (`3C1C`) | `SCRAPS` | 2 bytes | Print position in Video RAM |
| `15407` (`3C2F`) | `XCOORD` | 1 byte | Last X plot coordinate |
| `15408` (`3C30`) | `YCOORD` | 1 byte | Last Y plot coordinate |
| `15409` (`3C31`) | `CURRENT` | 2 bytes | PFA of current vocabulary word |
| `15411` (`3C33`) | `CONTEXT` | 2 bytes | PFA of context vocabulary word |
| `15415` (`3C37`) | `STKBOT` | 2 bytes | Next free dictionary byte address (`HERE` = `15415 @`) |
| `15417` (`3C39`) | `DICT` | 2 bytes | Address of length field in newest dictionary word |
| `15421` (`3C3D`) | `ERR_NO` | 1 byte | Current error code (255 = no error) |
| `15422` (`3C3E`) | `FLAGS` | 1 byte | System flags (Bit 2=incomplete def, Bit 4=INVIS, Bit 6=compile mode) |

---

## 4. Supporting Reference Documents

For detailed documentation, stack traces, compiler mechanics, and missing standard Forth idioms, consult the detailed reference guides:

* [Dictionary Reference (`references/dictionary-ref.md`)](file:///Users/pgas/proj/SDLAce/.agents/skills/jupiter-ace-forth/references/dictionary-ref.md): Complete signature, semantics, and error codes for all 142 built-in ROM words.
* [Syntax and Compiler Guide (`references/syntax-and-compiler.md`)](file:///Users/pgas/proj/SDLAce/.agents/skills/jupiter-ace-forth/references/syntax-and-compiler.md): Complete guide to `DEFINER ... DOES>`, `COMPILER ... RUNS>`, `REDEFINE`, control structures, floating-point layout, Z80 assembly interfacing, and system memory.
* [Missing Standard Forth Words & Idioms (`references/missing-standard-forth-idioms.md`)](file:///Users/pgas/proj/SDLAce/.agents/skills/jupiter-ace-forth/references/missing-standard-forth-idioms.md): Standard FORTH-79 words absent in Ace FORTH and their idiomatic Ace FORTH definitions (`'`, `+!`, `KEY`, `COUNT`, `MOVE`, `CMOVE`, `FILL`, `-TRAILING`, `?`, `2VARIABLE`, `2CONSTANT`).
