**In progress.**

New opcodes/instructions were implemented in Soulcalibur 3, causing hanging and other irregular behavior to happen when loaded in Soulcalibur 2.\
This page will include information on how to fix these issues

## Opcode A5 25 XX

In the SC3 mot script you would change the following:
```
89 0091
A5 25 01
```

to:

```
8B 0008
89 0091
A5 01 02
```