Command Format:
The first two numbers are the operator, while the rest are the operand.

    1020 - This will add "20" and the accumulator, then store to the accumulator.
    21Hello - This prints "Hello"

These are the commands currently in fvm:

    10 - Addition       - Adds the operand and the accumulator and stores to the accumulator
    11 - Subtraction    - Same as Addition, but subtraction
    12 - Multiplication - Same as Addition, but multiplication
    13 - Division       - Same
    14 - Exponentiation - Same
    15 - Modulo         - Same

    20 - Accumulator Output - Prints the accumulator
    21 - Operand Output - Prints the operand
    22 - Input - Prompts for input and stores to the accumulator. The display text is the operand.

    30 - Accumulator Set - Sets the accumulator to the operand
    31 - Memory Set - Set the memory position provided by the operand to the accumulator
    32 - Memory Load - Load the content of the memory location provided by the operand into the accumulator.

