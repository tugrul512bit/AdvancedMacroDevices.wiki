This module can be customized and is used for controlling other components in the CPU.

By default, it can control everything and this causes it to become more expensive per area & take more power/transistors to use. Optionally, player can disable (or enable) some features to optimize for price, performance, power or a balance of all.

Control module can do:

- select which ALU/FPU to send "compute" opcode to
- or select which CACHE to get result from, if opcode result is cached in-front of ALU (for very expensive operations like integer division / floating-point power)
- keep track of "context" for branch-prediction (if relevant skills are unlocked)
- keep track of "context" for out-of-order execution (if relevant skills are unlocked)
- keep track of "special function" computations on simple ALU systems (by looping until result is converged or by using multiple ALUs in polynomial approximation)
- select which BUS to reach an ALU/FPU more efficiently

Player may choose only few of these features and distribute rest of features to multiple CONTROL modules for efficiency or design simplicity.

CONTROL UNIT module only commands ALU/FPU/DECODE/REGISTER modules. Those modules manage their own requirements on their own. For example, ALU generates a memory request after CONTROL UNIT sends "c = a + b" where a and b are memory operands. Then a CACHE CONTROL or MEMORY CONTROL module connected to the same BUS can take that request and serve data directly to ALU. CONTROL becomes client of ALU, ALU becomes client of CACHE, CACHE becomes client of RAM.

