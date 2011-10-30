# C64 implementation of Ultima IV

## Notes
* Uses hires bitmap mode, instead of character mode
* Texts are encoded in modified PETSCII (Apple II hack?)
  * Upper case "A" c1, lower case "a" e1 
  * "YOU HEAR" -> d9 cf d5 a0  c8 c5 c1 d2
  * "Afterlife?..." -> c1 e6 f4 e5  f2 ec e9 e6  e5 bf ae ae  ae
* Raster input is not enabled. Does the game use busy loop?

## Definitions
* Char-cell is a 8x8 bitmap
* Tile is a 2x2 matrix of char-cells

## Memory map
* $0400 screen bitmap colors: one byte per 8x8 block, 4 bits for foreground and 4 bits for background color
* $2000 screen bitmap: 320x200 1 bit pixels, in 8x8 blocks (char-cells)
* $b000 tile bitmaps: two top char-cells
* $c000 tile bitmaps: two bottom char-cells
* $e400 fonts for 8x8 characters