# Memory map

| **Address** | **Description** | **Notes** |
|---|---|---|
| $10 | Map X | Player X coordinate on map (world map, town) |
| $11 | Map Y | Player Y coordinate on map (world map, town) |
| $18 | Copy of Map X | Copy of Map X while in town? |
| $19 | Copy of Map Y | Copy of Map Y while in town? |
| $1a | Current town | 00=world map, 01=LB castle, 06=Britain |
| $1b | | |
| $1c | Floor/level? | Castle floor? dungeon level? |
| $1e | Current player icon | Current tile used for rendering player location on viewport. Used by D)escend ($1f=Normal, $18=Balloon, etc) |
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
| $8b00 - $8eff | Town map buffer | Map buffer in town mode. one 32x32 matrix |
| $8F00 - $8FFF | Town inhabitants | Initial data read from disk. Max 32 inhabitants? see $AC00 |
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
| $AC00 - $ACFF | Town inhabitants | Working data. Max 32 inhabitans, 8 bytes per inhabitant: tile, x, y, iniTile, iniX, iniY, type (01=isMoving,80=isMerchant,ff=animal/monster), talkType.|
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
