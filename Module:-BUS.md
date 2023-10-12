Bus module is the backbone of communication inside the CPU. It is the only way of sending data, command and address from one module to another.

![unified bus](https://github.com/tugrul512bit/AdvancedMacroDevices/blob/master/wiki/bus.jpg)

To maintain a balance between realism and fun, the BUS is given some features:

- it works like a conveyor belt in a factory
- it has unified address/data/instruction line
- each BUS module has a circular data-path inside, leading to 4-way parallelism on maximum 4 connected modules
- each BUS module checks all of its connections to generate a list of "I am connected to X module, and Y module, etc" pointers to let other modules know what it is connected to. Then a module can easily select which BUS to send data by various patterns like Round-Robin, automatic re-Routing and reserving.

Since it is a unified BUS, total available bandwidth per line can be 100% used by any type of data/instruction/address that can unlock better performance for certain softwares. 

Player can change the way BUS is accessed:

- default: all to all available, with all kinds of data allowed
- optionally dedicated to single module id as source to another module id as destination (or both ways instead of one-way)
- optionally dedicated to single module type as source to another module type as destination
- optionally dedicated to N concurrent data in-flight
- optionally dedicated to a specific data type (plain data, instruction, opcode, address, interrupt)
- optionally reserved by a connected module (to overcome some deadlocks)

Since each BUS module has 4 connection points on a circular path with only few resources, it can:

- concurrently handle 4 I/O operations on 4 connections
- take 3 iterations to reach maximum distance (counter-clockwise next), minimum 1 iteration (clockwise next)
- has 2x,3x,...10x the frequency of CPU/other modules to ease the latency problems
- connect to other BUS modules to make long chains of data-paths spanning whole CPU at the same time carrying more data in-flight to help evading deadlocks

-----

Example use-case of unified circular BUS as a "single-bus architecture" on 6x2 grid:

```
+-------+-------+-------+-------+--------+-------+
| CACHE | CACHE | CACHE | ALU   | CONTROL| DECODE|
| BANK  | BANK  |CONTROL|       |        |       |       
+-------+-------+-------+-------+--------+-------+
|  BUS  |  BUS  |  BUS  |  BUS  |   BUS  |  BUS  |
+-------+-------+-------+-------+--------+-------+
|       |       |  RAM  |       |        |       |
+-------+-------+-------+-------+--------+-------+

```

- The rightmost BUS would receive only instructions and opcodes
- The leftmost BUS would occasionally receive instructions or data that are cached by cache-control (for decode or for alu)
- middle bus units would be actively used for all kinds of data from instructions to opcodes to data
- if player unlocks high level of electronics skills and SIMT or SIMD technologies, this would improve some bottlenecks here (like releasing some bandwidth for more data by reducing instructions)
- this particular design may or may not deadlock

---

Each BUS module carries 4 data nodes with information about:

- source module type of data (for receiving results back, retirement, looping back for computing special functions)
- destination module type of data (in case re-routing or load-balancing is allowed)
- source module id
- destination module id
- data type (instruction, opcode, address, data, interrupt)
- data value
- context type (for out-of-order execution, branch-prediction, special-function computation, n-way threading per core, lanes of SIMD/SIMT, etc)
- context id
- list of "I am connected to THIS type of module at THAT many jumps far from here" so that any connected module knows shortest paths to some resources
- reservation id (when reserved for a module temporarily, possibly for solving a dead-lock)
- reservation type (so some other modules with same type can contribute to same BUS while blocking other modules, optional)