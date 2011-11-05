# Test page

asdfasd fasd <a name="foo"/> fasd fasd fasd fasd fasdf 

## h2 heading
this is a [link](#foo)

## Disassembly

One line:
`LDA [#$60](test)`

Code block:

A52F   AD 14 A5   LDA $A514;
A532   48         PHA 
A533   18         CLC 
A534   69 B0      ADC #$B0
A536   8D B5 A5   STA $A5B5
A539   68         PLA 

Code block:

    foo
    bar
    lda 45

Code block:

>     .A52F   AD 14 A5   LDA $A514
>     .A532   48         PHA 
>     .A533   18         CLC 
>     .A534   69 B0      ADC #$B0
>     .A536   8D B5 A5   STA $A5B5
>     .A539   68         PLA 
