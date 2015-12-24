From `rtl/control.v`, it appears that iDEA supports several instruction format paterns.

* Type R instructions are regular two register input, one register output instructions.  This class includes normal arithmetic and logical functions.
* Type I instructions support one register input, one register output, and a sixteen-bit immediate value.  This class includes arithmetic and logical operations with immediates and conditional branches based on comparison of the register to the immediate.
* Type J instructions include an absolute branch instruction with twenty one-bit immediate for absolute address.  (What is the `JAL` instruction?)

Table of instruction formats:

     31     25    20    15    10    5   0
    |opcode|  ra |  rb |  rd | ??  |funct|    Type R
    |opcode|  ra |  rd |  immediate      |    Type I
    |opcode|   target?                   |    Type J

Questions:
* It looks like instruction `JAL` is hard-coded to do something with register 31.  Is this correct?  What does it do?  Is this something like a "return from subroutine" instruction, and register 31 is the return address?  (Just guessing.)

* What happened to the three register read instructions like `madd` and `mac` and `msub`?

* It looks like instead of the simple `LDR` and `STR` instructions have been replaced by the traditional long list of instructions for loading/storing different widths.  True?
