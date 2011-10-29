# C64 implementation of Ultima IV

## Notes
* Uses hires bitmap mode, instead of character mode
* Texts are not stored in petscii/ascii

## Definitions
* Char-cell is a 8x8 bitmap
* Tile is a 2x2 matrix of char-cells

## Memory map
* $0400 screen bitmap colors: one byte per 8x8 block, 4 bits for foreground and 4 bits for background color
* $2000 screen bitmap: 320x200 1 bit pixels, in 8x8 blocks (char-cells)
* $b000 tile bitmaps: two top char-cells
* $c000 tile bitmaps: two bottom char-cells
* $e400 fonts for 8x8 characters