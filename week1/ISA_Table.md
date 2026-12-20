# 8-bit CPU - Instruction Set Architecture

## Instruction Format
- Total instruction size: 8 bits
- Opcode: 4 bits
- Operand: 4 bits

## Instruction Set Table

| Instruction | Opcode | Operation |
|---|---|---|
| LOAD | 0000 | ACC = Memory[Address] |
| STORE | 0001 | Memory[Address] = ACC |
| ADD | 0010 | ACC = ACC + Memory[Address] |
| SUB | 0011 | ACC = ACC - Memory[Address] |
| AND | 0100 | ACC = ACC AND Memory[Address] |
| JMP | 0101 | PC = Address |
| JZ | 0110 | If ACC = 0, PC = Address |
| HALT | 0111 | Stop CPU execution |

## Registers
- Program Counter (PC)
- Instruction Register (IR)
- Accumulator (ACC)

## Memory
- 16 address locations
- 8-bit data
