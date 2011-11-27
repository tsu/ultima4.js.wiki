# C64 implementation of Ultima IV

## Links
* [Memory map](Memory map)

## Notes
* Uses hires bitmap mode, instead of character mode
* Texts in memory are encoded in modified PETSCII (Apple II hack?)
  * Upper case "A" c1, lower case "a" e1 
  * "YOU HEAR" -> d9 cf d5 a0  c8 c5 c1 d2
  * "Afterlife?..." -> c1 e6 f4 e5  f2 ec e9 e6  e5 bf ae ae  ae
  * Hmm. It seems U4 uses upper half of the byte for "ascii encoding", which might be an Apple II quirk. Easy conversion might be toggling the 7th bit.
* Texts in disk are in uppercase PETSCII/ASCII
* Raster interrupt is not enabled. Does the game use busy loop?
* Some numbers are stored in binary coded decimal, [BCD](http://en.wikipedia.org/wiki/Binary_coded_decimal#Application)

## Definitions
* Char-cell is a 8x8 bitmap
* Tile is a 2x2 matrix of char-cells
* Viewport is 11x11 tiles, 121 in total
* Map block is 16x16 tiles


## Subroutines (in world map mode)
| **Start** | **End** | **Description** |
|---|---|---|
| **$0821** | | Write text on console. String is after the JSR. RTS to next byte *after* string |
| $0928 | $0939 | copy blocks in map buffer: to left? |
| $093A | $094B | copy blocks in map buffer: to right? |
| $094C | $095D | copy blocks in map buffer: to up? |
| $095E | $096F | copy blocks in map buffer: to down? |
| $0c72 | $0f55 | Long. Called often. One task is updating the tiles in viewport. Update screen? |
| $0f78 | $0f83 | |
| $0f84 | $0f8f | |
| $0f90 | $1029 | Long. |
| $102A | $1040 | |
| $1041 | $1052 | |
| $1053 | $1061 | |
| $1426 | $144e | |
| $143A | $144e | weird subroutine inside [$1426](#code_1426) sub, sharing the RTS!? |
| $148B | $14a8 | |
| $14A9 | $14cb | |
| $14CC | $14d8 | |
| $15f5 | $160d | |
| $1572 | $1577 | Jump table with 5 "LSR A". C: >> |
| $1578 | $157d | Jump table with 5 "ASL A". C: << |
| $157e | $15a0 | Read keyboard |
| $15a1 | $15c3 | keyboard related? |
| $160e | $16fc | Long and interesting one. |
| $1865 | |
| **$621e** | $62c5 | Called on every command. Evaluate commnd? |
| $a100 | $a125 | Some kind of init/setup routine, bunch of JMPs
| [$A52F](code-a52f) | $a553 | **Read/write block** from track ($a513), sector ($a512) disk to ($0e) |
| $A56D | $a594 | Guess: setup something before block read? |
| $a601 | $a623 | Accessing disk. two bytes of data after RTS |
| $A65D | $a668 | Branched from $a601-routine |
| $A669 | $a673 | |
| $A674 | $a68e | |
| $A696 | $a69b | IRQ handler (as pointer value at $FFFE). Store BIT $FF69 into $7B |
| $a6bb |  | NMI Handler |
| **$ec89** | $ecc3 | Seems important. Preserves registers. Handles timer interrupt ($dc0d bit #0). Ends with JMP($ecc2). No RTS. Called from timer and jump back to timer irq?|
| $ecc4 | $ecd5 | |
| **$ee66** | $f04c | Huge one. Must be one of main routines... |


## Kernal routines called from (JSR)
| **Name** | **Address** | **Called from** |
|---|---|---|
| CHKIN  | $FFC6 | a543 a631 |
| CHKOUT | $FFC9 | a559 a56f a5bf |
| CHRIN	 | $FFCF | a548 a634 a63e a644 |
| CHROUT | $FFD2 | a560 a57b a5b0 a5cb |
| CLOSE	 | $FFC3 | a66b a670 |
| CLRCHN | $FFCC | a550 a566 a58e a5d2 a64b |
| OPEN	 | $FFC0 | a5f4 a616 |
| SETLFS | $FFBA | a5f1 a613 |
| SETNAM | $FFBD | a5e5 a607 |
| READST | $FFB7 | a5f7 a619 |
| SETMSG | $FF90 | a467 |
| [CHROUT](http://www.devili.iki.fi/Computers/Commodore/C64/Programmers_Reference/Chapter_5/page_278.html) | $FFD2 | a560 a57b a5b0 a5cb e10c f135 f5c9 f726 f759 |



## Tiles
| **Id** | **Description** |
|---|---|
| $00 | deep sea |
| $01 | sea (next to land) |
| $02 | shallow sea |
| $04 | plain ground |
| $05 | forest |
| $06 | hills |
| $07 | mountains |
| $0a | town |
| $0d | Lord British castle, left |
| $0e | Lord British castle, center |
| $0f | Lord British castle, right |
| $1f | Player icon (shield & sword) |
| $c7 | Skeleton |
| $7e | not visible (black) |

## Disk images

### Game (disk A)

| **Block** | **Length** | **Description** | **Notes** |
|---|---|---|---|
| $f7 - $fa | 4 | Font | 8x8 char bitmaps. In PETSCII/ASCII order, 127 chars |
| $167 - $186 | 32 | World map tiles | World map tiles |
| | |

### Towne (disk B)

| **Block** | **Description** | **Notes** |
|---|---|---|
| $00 | ??? | Unused? |
| $01 -> | Dialog texts? | |
| $101 -> | Town maps? | |
| | |

### Britannia (disk C)

| **Block** | **Description** | **Notes** |
|---|---|---|
| $00 | ??? | Unused? |
| $01 - $100 | World map | 16x16 matrix of map blocks (16x16 tiles). Order left->right, top->down. Map block 101 ($65) is the starting location, with Lord British castle |

### Dungeon (disk D)

## On time

* Game runs on timer interrupt ($a696) @ 40hz. One tick.
* Spinning cursor has 4 faces. One face stays for 8 ticks. 
* Animated tiles and monsters animations advances after 8 ticks.
* Cursor rotates in 32 ticks.
* Game displays "Pass" (end round) after 32 cursor rotations.