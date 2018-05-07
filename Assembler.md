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

### Memory

### Multiple Register Memory

### Pseudo-Ops


