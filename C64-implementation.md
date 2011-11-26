# C64 implementation of Ultima IV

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

## Memory map
| **Address** | **Description** | **Notes** |
|---|---|---|
| $10 | Map X | Player X coordinate on map (world map, town) |
| $11 | Map Y | Player Y coordinate on map (world map, town) |
| $18 | Copy of Map X | Copy of Map X while in town? |
| $19 | Copy of Map Y | Copy of Map Y while in town? |
| $1a | Current town | 00=world map, 01=LB castle, 06=Britain |
| $1b | | |
| $1c | Floor/level? | Castle floor? dungeon level? |
| $48 | Current tile | Current tile code (at player location)? |
| $49-$4c | Surrounding tiles | Tiles around player: North, South, East, West |
| $4e | Cursor X | Console cursor x coordinate? |
| $0400 - $07ff | screen bitmap colors | one byte per 8x8 block, 4 bits for foreground and 4 bits for background color |
| $0800  | Jump table | List of JMP $XXXX instructions. |
| $0EAE | ??? | modified code variable in $0c72, lower byte (79) in LDY $AE79. Current tile number while drawing? |
| $1bbb - $1fb8| Names | List of names (towns, armor, monster, weapons, dungeons, etc) in a weird format, where chars are in U4-format (7th bit set) except that last char of the string which has a clear 7th bit. Not normat null ending strings. |
| $2000 - $3f40 | screen bitmap | 320x200 1 bit pixels, in 8x8 blocks (char-cells) |
| $4000 -> | Code |
| $519A | Town X | Table of 32 town X coordinates: town, dungeons, ruins |
| $51BA | Town Y | Table of 32 town Y coordinates: town, dungeons, ruins |
| $9f49 | ??? | RIFO LDA $9F49,Y. Data for subroutine, right after RTS? |
| $A000 - | ??? | Guess: some core basic data, game state? |
| $a000 | |
| $a001 | |
| $a002 - $a003 | pointer to map block buffer, eg. e900? |
| $a004 - $a005 | block # to read? | mapped into $a512-$a513 as sector # and track # |
| $a4e4 - $a507 | Sectors per track | Array: [1]=21, [18]=19, etc |
| $a510 - $a511 | Temp variables | Used in block -> track/sector mapping |
| $a512 | Sector number | Sector number in disk access ($a52f) |
| $a513 | Track number | Track number in disk access ($a52f)  |
| $aa00 - $aa0f | Player 1 name | Player 1 name, max 15 chars + $00 |
| $aa10 | Player 1 attr? | $7b=female, $5c=male. + something else? |
| $aa11 | Player 1 profession | 0=mage, 1=bard, 2=fighter, 3=druid, 4=tinker, 5=paladin, 6=ranger, 7=shepherd (8=guard, 9=merchant, a=bard, ...) |
| $aa12 | Player 1 status?| $c4=D, $c7=G, $d0=P |
| $aa13 | Player 1 STR | in BCD |
| $aa14 | Player 1 DEX | in BCD |
| $aa15 | Player 1 INT | in BCD |
| $aa16 | Player 1 MP | magic points in BCD |
| $aa17 | Player 1 LV ? | |
| $aa18 - $aa19 | Player 1 HP | hit points in BCD |
| $aa1a - $aa1b | Player 1 HM ? | in BCD |
| $aa1c - $aa1d | Player 1 EX | in BCD |
| $aa1e | Player 1 weapon | 0=hands, 1=staff |
| $aa1f | Player 1 armour | 0=skin, 1=cloth |
| $ab10 - $ab11 | Party food | in BCD |
| $ab12 | Party food decimals | hundredths of food 99..00. Decrements by one every turn |
| $ab13 - $ab14 | Party gold| in BCD |
| $ac00 | ??? | referenced in form of LDA $AC00,X |
| $ac20 | ??? | referenced in form of LDA $AC20,X |
| $ac40 | ??? | --"-- |
| $ac60 | ??? | --"-- |
| $ae00 | tiles in viewport | 121 tiles (< $80 (128)). Used in $0c72 while drawing tiles |
| $ae80 | ??? | used in LDA $AC00; STA $AE80,Y; loop. Copy of data from $ae00? |
| $af00 | input string buffer | |
| $b000 | tile bitmaps | top two char-cells (256 tiles: 2*8*256 = 4096 = $1000) |
| $c000 | tile bitmaps | bottom two char-cells |
| $e000 | ??? | gfx related? Referenced in form of LDA $E000,Y |
| $e0c0 | ??? | gfx related? Rerefenced in form of LDA $E0C0,Y |
| $e1b0 | tile bitmap colors | Referenced in form of LDA $E1B0,X |
| $e400 - $e7ff | font | 8x8 bit characters. 1kb, 128 chars. Last 4 are the spinning cursor |
| $e800 - $ebff | world map buffer | 1kb: 1024 tiles in 4 16x16 blocks: TL, TR, BL, BR |
| $ec00 -> | code | |
| $ec82 - $ec83 | Timer value | for timer A , value 0x63e7 = 25575, which is 40.00 Hz (PAL) or 38.51 Hz (NTSC) |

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