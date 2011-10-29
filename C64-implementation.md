# C64 implementation of Ultima IV

## Notes
* Uses hires bitmap mode, instead of character mode
* Texts are not stored in petscii/ascii

## Memory map
* $0400 screen bitmap colors: one byte per 8x8 block, 4 bits for foreground and 4 bits for background color
* $2000 screen bitmap: 320x200 1 bit pixels, in 8x8 blocks
* $e400 fonts for 8x8 characters