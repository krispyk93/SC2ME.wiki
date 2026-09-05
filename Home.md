# MOT Script Bytecode

**All RAM addresses are for NTSC-U version of Soulcalibur 2 unless otherwise noted.**

0x810098C0 mitsurugi exhibition mot address
 * +74C script 0 bytecode offset

0x8004fdbc
 * r0 = current script byte, r29 = script address, r26 = script offset from address

## Opcodes

Consists of 43 (0x2B) different opcodes. Opcodes are are taken from the bytecode and performing an AND operation with 0x7F

### Last Bit
If the last bit is set, the code below gets executed. Seems to push the value (taken after reading the opcode) onto a stack.\
C++ code generated from Ghidra, 0x8004fd88 function:\

```cpp
// value = signed short, value read after processing opcode?
// DAT_802d627e = signed short, pointer relative to stack address
// DAT_802d6280 = unsigned short, stack max size
// DAT_802d6284 = short pointer, pointer to the stack
// DAT_802D6288 = stack? consists of 16 bit short values, 0x800 bytes in size
// DAT_802D6A88 = address where values get popped to?

if ((bytecode & 0x80) != 0) {
      DAT_802d627e = DAT_802d627e - 1 & (ushort)DAT_802d6280;
      *(short *)(DAT_802d6284 + (short)DAT_802d627e * 2) = (short)value;
}
```

### Opcode list

0x8004FD88 Function - parses opcodes

```
00 - no operation
01 XXXX - sets unkVar to short specified in XXXX, does something with stack if unkVar is not 0
02 - does something with stack if unkVar is not 0, then returns from function
03 XXXX - set new script pointer to short specified in XXXX
04 XXXX - same as 03?
05
06 - same as 02?
07
08
09 XXXX - set value to short specified in XXXX
0A
0B XXXX - same as 09?
0C
0D
0E
0F
10
11
12
13
14
15
16
17
18
19
1A
1B
1C
1D
1E
1F
20
21
22
23
24
25 XXYY - pops YY values from stack, executes sub opcode XX. see Opcode 25 Sub Opcodes below
26
27
28 XXXX - pop value from stack, jump to XXXX if popped value is true
29 XXXX - pop value from stack, jump to XXXX if popped value is false
2A XXXX - jump to XXXX
```

---

#### Opcode 25 Sub Opcodes

Jump table addresses for sub opcodes located at 0x8025E528 

```
00
01 - store popped value to Player + 0x275E, executes different code based on popped value, function 0x80058480
02
03
04
05
06
07
08
09
0A
0B
0C
0D
0E
0F
10
11
12
13
14
15
16
17
18
19
1A
1B
1C
1D
1E
1F
20
21
22
23
24
```
##### Opcode 25 Sub Opcode 01
function 0x80058480

old notes, copy/pasted for now\
values are from the 8B/89 XXXX opcodes set before this instruction

```
0002 direction check // compare Player+0x3C with 2nd 0x8B value // 80059a04 routine
0003 button check? // // & compare Player+0x44 with 2nd 0x8B value // 80059bf4 routine
0005 button check // compare Player+0x20 with 2nd 0x8B value // 80059CF0 routine // little endian?
0006 button check? //
0008 frame compare? // load half at *((Player+2744) + 0x1C) //8005ab58 routine
0009 read value at *(Player + 0x2744) + 0x24
000E 
0010 read value at *(Player + 0x2744) + 0x26
0020 hold button for certain amount of frames?
002B Input command check? 2nd value = command type (cmd.txt) Player+64+val2+0x3BC // 8005a234 routine
002C Input command check? 2nd value = command type (cmd.txt) Player+val2+0x3BC // 8005a234 routine
0079 
```