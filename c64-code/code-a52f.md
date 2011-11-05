# A52F - read block
    
    .A52F   AD 14 A5   LDA $A514
    .A532   48         PHA 
    .A533   18         CLC 
    .A534   69 B0      ADC #$B0
    .A536   8D B5 A5   STA $A5B5
    .A539   68         PLA 
    .A53A   C9 02      CMP #$02
    .A53C   F0 16      BEQ $A554
    .A53E   20 6D A5   JSR $A56D
    .A541   A2 02      LDX #$02
    .A543   20 C6 FF   JSR $FFC6
    .A546   A0 00      LDY #$00
    .A548   20 CF FF   JSR $FFCF
    .A54B   91 0E      STA ($0E),Y
    .A54D   C8         INY 
    .A54E   D0 F8      BNE $A548
    .A550   20 CC FF   JSR $FFCC
    .A553   60         RTS 
