The idea is to get close to ppc naming convention.

1. on 31bit, destination arithmetic and logical operations are 32bit in size
2. on 64bit, they are 64bit in size.
3. Load/Store/Add/Sub/Cmp have macro assembler versions. Depending the situation, it might generate different instructions.
4. The name specifies the length of the Memory operand. Could be: Register(R)/DWord(DW)/Word(W)/Short(S)/Byte(B)/Pointer(P). If not specified, the memory operand is 32bit in length.
5. The name should also specify the type of the operation by appending 'l' to indicate it is a logical operation. If not specified, it is arithmetic. 
6. Examples: Cmpl -- compare logical of a register with 32bit operand; AddS -- add double word arithmetic to register.
 