## State Machine
Cycles the two processor stages
* Load Instruction (LDI)
* Execute (EXC).
## Conditional Logic
Controls Move (MOV) output signal for transport bus data transfers.
## Program Counter
16-bit program counter incremented at the start of EXC.  
Address output during LDI only.  
Asynchronous loading for jumps.
## Instruction Decoder
Loads instruction register during LDI.  
Decodes instruction type
* Move (MV)
* Move if Carry (MVC)
* Move if Zero (MVZ)
* Move Immediate (MVI).

Decodes transport bus destination and source locations for transfer.