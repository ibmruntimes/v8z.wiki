Welcome to the v8z wiki!

## Naming convention of the Macro Assemblers in v8z

1. on 31bit, destination arithmetic and logical operations are 32bit in size
2. on 64bit, they are 64bit in size.
3. Load/Store/Add/Sub/Cmp have macro assembler versions. Depending the situation, it might generate different instructions.
4. The name specifies the length of the Memory operand. Could be: DWord/Word/Short/Byte/P (P is short for Pointer)
5. The name should also specify the type of the operation (Arithmetic or logical). If not specified, it is logical. 
 
