Bus module is the backbone of communication of whole CPU. It is the only way of sending data, command and address from one module to another module.

![unified bus](https://github.com/tugrul512bit/AdvancedMacroDevices/blob/master/wiki/bus.jpg)

To make CPU designing give more fun without losing much reality, BUS has some features:

- it has unified address/data/instruction line
- each BUS module cell has circular connection & data propagation inside itself, leading to 4-way parallelism on maximum 4 connected modules
- each BUS module checks all of its connections to generate a list of "I am connected to X module, and Y module, etc" pointers to let other modules know what it is connected to.

Since it is a unified BUS, total available bandwidth per line can be 100% used by any type of data/instruction/address that can unlock better performance for certain softwares. 

Player can change the way BUS is accessed:

- default: all to all available, with all kinds of data allowed
- dedicated to single module id as source to another module id as destination (or both ways instead of one-way)
- dedicated to single module type as source to another module type as destination
- dedicated to N concurrent data in-flight
- dedicated to a specific data type (plain data, instruction, opcode, address, interrupt)