# C64 implementation of Ultima IV

### Table of contents
* [Memory map](Memory map)
* [Subroutines](Subroutines)
* [Usage of kernal routines](Kernal usage)

### Notes
* Uses hires bitmap mode, instead of character mode
* Texts in memory are encoded in modified PETSCII (Apple II hack?)
  * Upper case "A" c1, lower case "a" e1 
  * "YOU HEAR" -> d9 cf d5 a0  c8 c5 c1 d2
  * "Afterlife?..." -> c1 e6 f4 e5  f2 ec e9 e6  e5 bf ae ae  ae
  * Hmm. It seems U4 uses upper half of the byte for "ascii encoding", which might be an Apple II quirk. Easy conversion might be toggling the 7th bit.
* Texts in disk are in uppercase PETSCII/ASCII
* Raster interrupt is not enabled. Does the game use busy loop?
* Some numbers are stored in binary coded decimal, [BCD](http://en.wikipedia.org/wiki/Binary_coded_decimal#Application)

### Definitions
* Char-cell is a 8x8 bitmap
* Tile is a 2x2 matrix of char-cells
* Viewport is 11x11 tiles, 121 in total
* Map block is 16x16 tiles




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