# Jupiter Ace Forth - Syntax, Architecture & Compiler Guide

This guide details the advanced structural mechanisms, memory layouts, compiler internals, and Z80 machine code interfacing unique to **Ace FORTH** on the Jupiter Ace microcomputer.

---

## 1. Custom Defining Words (`DEFINER ... DOES>`)

Unlike Standard FORTH-79 which uses `: name CREATE ... DOES>`, Ace FORTH provides a dedicated, elegant pair of words: **`DEFINER`** and **`DOES>`**.

### Syntax Structure
```forth
DEFINER defining_word_name
   ( compile-time code: creates header & fills parameter field )
DOES>
   ( run-time code: executed when words defined by defining_word_name are called )
;
```

### Execution Mechanics
1. **Compilation Phase**: When `defining_word_name` is executed to define `new_word`, Ace FORTH creates a dictionary header for `new_word` and executes the code between `DEFINER` and `DOES>`.
2. **Runtime Phase**: When `new_word` is subsequently executed, Ace FORTH automatically pushes `new_word`'s **Parameter Field Address (PFA)** onto the data stack and executes the code between `DOES>` and `;`.

### Example: Custom Array Definer
```forth
DEFINER ARRAY
   ( length -- )
   2 * ALLOT   ( allocate 2 bytes per element in parameter field )
DOES>
   ( index pfa -- element_address )
   SWAP 1- 2 * +
;

( Usage: Define a 10-element array named NUMS )
10 ARRAY NUMS

( Store 42 into 3rd element of NUMS )
42 3 NUMS !

( Fetch value from 3rd element of NUMS )
3 NUMS @ .  ( prints 42 )
```

---

## 2. Custom Compiling Words (`n COMPILER ... RUNS>`)

Ace FORTH features a unique mechanism for creating custom immediate / compiling words that compile inline operand data into definitions: **`COMPILER`** and **`RUNS>`**.

### Syntax Structure
```forth
n COMPILER compiling_word_name
   ( compile-time code: specifies how many bytes n to allocate in operand field )
   ( and compiles values into dictionary using , or C, )
RUNS>
   ( run-time code: executed when compiled word runs )
   ( receives operand_field_address on data stack )
;
```
* If `n = -1`, the operand field has variable size. The compile-time code must write the length of the operand field into the first 2 bytes.

### Example: `2LITERAL` (Compiling 4-byte Floats / Double Integers)
```forth
4 COMPILER 2LITERAL
   ( ud1 ud2 -- )
   SWAP , ,   ( compile 4 bytes into definition )
RUNS>
   ( operand_addr -- ud1 ud2 )
   DUP @ SWAP 2+ @
;
```

---

## 3. The `REDEFINE` Mechanism & Decompilation

Ace FORTH is unique among classic Forth implementations because it compiles words into a binary threaded structure while retaining full decompilation metadata for `LIST` and `EDIT`.

### Dictionary Header Binary Layout

Every word in the dictionary consists of a **Header** followed by its **Parameter Field**:

```
+------------------+------------------+------------------+------------------+------------------+-------------------+
|  Name Field      |  Length Field    |  Link Field      | Name Length Byte | Code Field (CFA) | Parameter Field   |
| (1..63 ASCII)    | (2 bytes)        | (2 bytes address)| (1 byte + flags) | (2 bytes address)| (Variable size)   |
+------------------+------------------+------------------+------------------+------------------+-------------------+
```
* **Name Field**: Character bytes of the word name. The last character has bit 7 set (added +128) to mark the end of the name.
* **Length Field**: Total length (in bytes) of the definition excluding the name field.
* **Link Field**: Pointer to the length field of the previously defined word in the current vocabulary.
* **Name Length Byte**: Character count (1..63). Bit 6 set (+64) marks an `IMMEDIATE` word.
* **Code Field (CFA)**: Pointer to the Z80 machine code that executes this word. `FIND` leaves the address of the Code Field on the stack.
* **Parameter Field Address (PFA)**: `PFA = CFA + 2`.

### `REDEFINE` Behavior
When `REDEFINE old_name` is executed:
1. Ace FORTH replaces the dictionary entry of `old_name` with the newest word in the dictionary.
2. It walks through the entire dictionary and updates all compiled compilation addresses (CFAs) pointing to the old definition so they point to the new definition.

---

## 4. Floating Point Representation (32-bit / 4 Bytes)

Ace FORTH implements a custom 32-bit floating point format occupying **two data stack cells** (4 bytes):

```
Lower Stack Cell (First 2 bytes):  Last 4 Binary Coded Decimal (BCD) digits (e.g. 3456)
Upper Stack Cell (Next 2 bytes):   First 2 BCD digits (e.g. 12) + Offset Exponent & Sign
```

### Format Specification
* **Mantissa**: 6 Decimal BCD digits (`.xxxxxx`), where the first digit is non-zero.
* **Exponent**: 7-bit offset exponent (`exponent + 64`), allowing exponents from -63 to +63.
* **Sign**: 1 bit (0 for positive, 1 for negative) stored in bit 7 of the upper byte.
* **Zero (`0.`)**: Represented by four zero bytes (`0 0`).

---

## 5. Memory Map & Hardware Addresses

### System Layout Table
| Address Range (Hex) | Address Range (Dec) | Use / Function |
| :--- | :--- | :--- |
| `0000 - 1FFF` | `0 - 8191` | 8 KB System ROM (Z80 code & ROM dictionary) |
| `2000 - 23FF` | `8192 - 9215` | Video RAM (Front Door - instant TV write) |
| `2400 - 26FF` | `9216 - 9983` | Video RAM (Back Door - noise-free display write) |
| `2701 - 27FF` | `9985 - 10239` | Pad RAM Workspace (254 bytes) |
| `2C00 - 2FFF` | `11264 - 12287` | Character Set RAM (128 user chars × 8 bytes) |
| `3C00 - 3C3F` | `15360 - 15423` | System Variables RAM |
| `3C40 - 3FFF` | `15424 - 16383` | User Dictionary, Data Stack, Return Stack |

### Critical System Variables
| Name | Address (Dec) | Type | Purpose |
| :--- | :---: | :---: | :--- |
| `FP_WS` | `15360` | 19 bytes | Scratchpad for floating-point calculation routines |
| `RAM` | `15384` | 2 bytes | First address past end of RAM |
| `HOLD` | `15386` | 2 bytes | Pointer to current position in Pad for formatted output |
| `SCRAPS` | `15388` | 2 bytes | Screen memory print address |
| `CURSOR` | `15392` | 2 bytes | Address of cursor in input buffer |
| `KEYCOD` | `15398` | 1 byte | ASCII code of last key pressed |
| `FRAMES` | `15403` | 4 bytes | Double-integer 50Hz frame counter clock |
| `XCOORD` | `15407` | 1 byte | X coordinate of last `PLOT` / `DRAW` pixel |
| `YCOORD` | `15408` | 1 byte | Y coordinate of last `PLOT` / `DRAW` pixel |
| `CURRENT` | `15409` | 2 bytes | PFA of current vocabulary |
| `CONTEXT` | `15411` | 2 bytes | PFA of context vocabulary |
| `STKBOT` | `15415` | 2 bytes | Next free dictionary memory address (`HERE`) |
| `DICT` | `15417` | 2 bytes | Pointer to length field of newest word |
| `ERR_NO` | `15421` | 1 byte | Active error number (255 = normal / no error) |
| `FLAGS` | `15422` | 1 byte | Bit 2=incomplete def, Bit 4=INVIS mode, Bit 6=compile mode |
| `BASE` | `15423` | 1 byte | Number conversion base (`BASE C@` / `BASE C!`) |

---

## 6. Z80 Machine Code & Hardware Interfacing

Machine code routines can be defined inside Ace FORTH parameter fields using `CODE` (defined with `DEFINER CODE DOES> CALL ;`) and executed via `CALL`.

### Requirements for Machine Code Routines
1. **Registers**: `IX` and `IY` must be preserved (or restored before returning). `IY` points to the error-checking / interpreter loop.
2. **Termination**: Machine code routines **MUST NOT** end with Z80 `ret` (`201`). They **MUST** terminate with `jp (iy)` (`253, 233` or hex `FD ED` / `FD E9`).
3. **Speed Control**: `FAST` alters `IY` to skip stack and BREAK key checks (~25% speedup). `SLOW` restores normal `IY` error checking.

### System Z80 Restarts (`rst`)
* `rst 8` (`207` / `0xC7`): Outputs character in Z80 `A` register to screen (or redirected vector `EXWRCH`).
* `rst 16` (`215` / `0xD7`): Pushes Z80 `DE` register pair onto FORTH data stack.
* `rst 24` (`223` / `0xDF`): Pops top of FORTH data stack into Z80 `DE` register pair.
* `rst 32` (`231` / `0xE7`): Triggers `ABORT` with error code following the `rst 32` byte.
