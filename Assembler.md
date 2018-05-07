### Arithmetic

| OpCode | Operation |
|:--------|:----------------|
| [ADD Rd, Rn, op2](#add) | Rd := Rn + op2 |
| [SUB Rd, Rn, op2](#sub) | Rd := Rn - op2 |
| [RSB Rd, Rn, op2](#rsb) | Rd := op2 - Rn |
| [ADC Rd, Rn, op2](#adc) | Rd := Rn + op2 + C |
| [SBC Rd, Rn, op2](#sbc) | Rd := Rn + op2 + (C-1) |
| [RSC Rd, Rn, op2](#rsc) | Rd := op2 - Rn + (C-1) |

### Bitwise Logical

| OpCode | Operation |
|:--------|:----------------|
| [AND Rd, Rn, op2](and) | Rd := Rn AND op2 |
| [ORR Rd, Rn, op2](orr) | Rd := Rn OR op2 |
| [EOR Rd, Rn, op2](eor) | Rd := Rn XOR op2 |
| [ BIC Rd, Rn, op2](bic) | Rd := Rn AND Not op2 |

### Move

| OpCode | Operation |
|:--------|:----------------|
| [MOV Rd, op2](mov) | Rd := op2 |
| [MVN Rd, op2](mvn) | Rd := Bitwise Invert Op2 |

### Compare

| OpCode | Operation |
|:--------|:----------------|
| [CMP Rn, op2](#cmp) | Set NZCV on Rn - op2 |
| [CMN Rn, op2](#cmn) | Set NZCV on Rd + op2 |
| [TST Rn, op2](#tst) | Set NZ on Rd AND op2 |
| [TEQ Rn, op2](#teq) | Set NZ on Rd EOR op2 |

### Memory

| MEM | Effective Address (EA) | indexing |
|:-------|:-------------|:-----------|
| [Rb] | Rb | None |
| [Rb,#N] | Rb + N | None |
| [Rb, Rx] | Rb + Rx | None |
| [Rb, Rx, LSL #S] | Rb + Rx* 2^S | None |
| [Rb,#N]! | Rb + N | Rb := EA |
| [Rb, Rx]! | Rb + Rx | Rb := EA |
| [Rb, Rx, LSL #S]! | Rb + Rx* 2^S | Rb := EA |
| [Rb],#N | Rb | Rb + N |
| [Rb], Rx | Rb  | Rb + Rx |
| [Rb], Rx, LSL #S] | Rb | Rb + Rx* 2^S |
| SYMBOL | SYMBOL | None |

LSL can be replaced by LSR, ASR.





| OpCode | Operation |
|:--------|:----------------|
| [LDR Rd, MEM](#ldr) | Word Load address MEM into Rd |
| [LDRB Rd, MEM](#ldrb) | Byte Load address MEM into Rd |
| [STR Rs, MEM](#str) | Word Store Rs into MEM |
| [STRB Rs, MEM](#strb) | Byte Store LS byte of Rs into MEM |

### Multiple Register Memory

### Pseudo-Ops


