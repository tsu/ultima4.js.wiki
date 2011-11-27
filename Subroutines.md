# Subroutines 
Memory map while game running in "world map mode". Town and dungeon mode might have some additional memory usage.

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
| **$621e** | $62c5 | Called after every command. Game main loop? |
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
