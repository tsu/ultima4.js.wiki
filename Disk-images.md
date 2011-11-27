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
| $101 - $155 | Town maps|  4 blocks per map (32x32 matrix) + 1 (padding?) block. Maps every 5 blocks. 257, 262,267, 272 etc. 17 maps in total |
| | |

### Britannia (disk C)

| **Block** | **Description** | **Notes** |
|---|---|---|
| $00 | ??? | Unused? |
| $01 - $100 | World map | 16x16 matrix of map blocks (16x16 tiles). Order left->right, top->down. Map block 101 ($65) is the starting location, with Lord British castle |

### Dungeon (disk D)
