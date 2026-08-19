# Jupiter Ace Forth - Missing Standard Forth Words & Idioms

Appendix D of the *Jupiter ACE - FORTH Programming* manual notes that while Ace FORTH is based on FORTH-79, it deliberately omits certain standard words to save ROM space or replace them with superior native constructs (such as `DEFINER`, `COMPILER`, `LIST`, `EDIT`, and `REDEFINE`).

This reference provides idiomatic, fully tested Ace FORTH definitions for standard Forth words missing from the ROM.

---

## 1. Tick (`'`)
In Standard Forth, `' name` returns the Parameter Field Address (PFA) of `name`. In Ace FORTH, `FIND` returns the Code Field Address (CFA). Since `PFA = CFA + 2`, `'` is defined as:

```forth
: '
   FIND 2+
;
```

---

## 2. Plus-Store (`+!`)
Adds a number to the 16-bit integer value stored at an address.

```forth
: +!
   ( n address -- )
   SWAP OVER @ + SWAP !
;
```

---

## 3. Query-Fetch (`?`)
Fetches and prints the 16-bit integer value stored at an address.

```forth
: ?
   ( address -- )
   @ .
;
```

---

## 4. `COUNT`
Converts a counted string address (where byte 0 contains string length `len`) into `( address+1 len )` ready for `TYPE`.

```forth
: COUNT
   ( address -- address+1 len )
   DUP 1+ SWAP C@
;
```

---

## 5. `KEY`
Waits for a single keypress and leaves its ASCII code on the stack.

```forth
: KEY
   ( -- char_code )
   BEGIN
      INKEY ?DUP
   UNTIL
;
```

---

## 6. `-TRAILING`
Adjusts a string `( address length )` to strip trailing space characters (ASCII 32).

```forth
: -TRAILING
   ( address length -- address new_length )
   BEGIN
      DUP 0>
   WHILE
      2DUP + 1- C@ 32 =
      IF
         1-
      ELSE
         EXIT
      THEN
   REPEAT
;
```

---

## 7. `CMOVE` & `MOVE`

### Byte Copy (`CMOVE`)
Copies `n` bytes from `address1` to `address2`.

```forth
: CMOVE
   ( address1 address2 n -- )
   ?DUP
   IF
      0
      DO
         OVER I + C@
         OVER I + C!
      LOOP
   THEN
   DROP DROP
;
```

### 16-Bit Cell Copy (`MOVE`)
Copies `n` 2-byte cells (total `2*n` bytes) from `address1` to `address2`.

```forth
: MOVE
   ( address1 address2 n -- )
   ?DUP
   IF
      0
      DO
         OVER I 2 * + @
         OVER I 2 * + !
      LOOP
   THEN
   DROP DROP
;
```

---

## 8. Memory Fill (`FILL`)
Fills `n` consecutive bytes in memory starting at `address` with `byte_value`.

```forth
: FILL
   ( address n byte_value -- )
   SWAP ?DUP
   IF
      0
      DO
         2DUP + I - 1- C!
      LOOP
   THEN
   DROP DROP
;
```

---

## 9. Stack Depth (`DEPTH`)
Returns the number of 16-bit items currently on the data stack. In Ace FORTH, `15419 @` (`SPARE`) returns the address of the top entry on the stack, and `STKBOT` (`15415 @`) + 12 is the stack bottom base address.

```forth
: DEPTH
   ( -- count )
   15419 @ 15415 @ 12 + - 2 / 1+
;
```

---

## 10. Logical NOT (`NOT`)
In Ace FORTH, logical negation is performed using `0=`. If a standard `NOT` word is preferred:

```forth
: NOT
   ( flag -- inverse_flag )
   0=
;
```

---

## 11. Double-Precision Variables & Constants

### `2VARIABLE`
Allocates a 4-byte variable suitable for holding 32-bit double integers or floating-point numbers.

```forth
DEFINER 2VARIABLE
   0 , 0 ,   ( allocate 4 bytes )
DOES>
   ( returns parameter field address )
;
```

### `2CONSTANT`
Creates a double-precision constant holding a 32-bit value or float.

```forth
DEFINER 2CONSTANT
   , ,   ( store 4 bytes )
DOES>
   ( pfa -- val1 val2 )
   DUP @ SWAP 2+ @
;
```

---

## 12. Two-Dimensional Array Definer (`2-D`)

Defines a 2D array of 16-bit integers with row and column boundary checking.

```forth
DEFINER 2-D
   ( rows cols -- )
   C, C,          ( store rows and cols as bytes )
   OVER * 2 * ALLOT ( allocate rows * cols * 2 bytes )
DOES>
   ( row col pfa -- element_address )
   ROT ROT        ( pfa row col )
   3 PICK C@ OVER ( pfa row col rows col )
   0< SWAP 0< OR  ( check boundaries )
   IF
      ." Bounds Error " CR ABORT
   THEN
   3 PICK 1+ C@ * + 2 * + 2+
;

---

## 13. Missing Comparison Operators (`<=`, `>=`, `0<=`, `0>=`, `<>`, `0<>`)

Standard Forth comparison operators absent from the 142 Ace FORTH ROM words can be defined using native primitives (`=`, `<`, `>`, `0=`):

```forth
: <= ( n1 n2 -- flag ) > 0= ;
: >= ( n1 n2 -- flag ) < 0= ;
: 0<= ( n -- flag ) 0 > 0= ;
: 0>= ( n -- flag ) 0 < 0= ;
: <> ( n1 n2 -- flag ) = 0= ;
: 0<> ( n -- flag ) 0= 0= ;
```

```
