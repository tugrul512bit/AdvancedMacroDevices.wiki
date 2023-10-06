ALU module consists of two parts:

- computation logic
- memory request generation logic

Computation logic has some state management:

- context
- result

Memory request generation is simple:

- prioritizes any REGISTER module found on same BUS connected to it because registers are direct storage without any address/line calculation
- second prioritization goes CACHE CONTROL because some designs benefit from quicker access to data than RAM
- lastly, it searches for MEMORY CONTROL units nearby because they are the only units that can serve data at this point


```
+-------+-------+-------+-------+--------+-------+-------------------+
|  BUS  |  BUS  |  BUS  |  BUS  |   BUS  |  BUS  | MEMORY CONTROLLER |
+-------+-------+-------+-------+--------+-------+-------------------+
| CACHE |       | ALU   |       |REGISTER|       |
+-------+-------+-------+-------+--------+-------+
|       |       |  BUS  |       |        |       |
+-------+-------+-------+-------+--------+-------+
|       |       |CONTROL|       |        |       |
+-------+-------+-------+-------+--------+-------+

```

- CONTROL sends command to ALU
- ALU sends command to REGISTER
- REGISTER sends command to CACHE
- CACHE requests data from MEMORY CONTROLLER
- MEMORY CONTROLLER returns data to CACHE
- CACHE returns data to REGISTER
- REGISTER returns data to ALU
- ALU computes c=a+b
- ALU returns data to CONTROL

if same command is repeated:

- CONTROL sends command to ALU
- ALU sends command to REGISTER
- REGISTER returns data to ALU
- ALU computes
- ALU returns data to CONTROL

if ALU is cached too:

```
+-------+-------+-------+-------+--------+-------+-------------------+
|  BUS  |  BUS  |  BUS  |  BUS  |   BUS  |  BUS  | MEMORY CONTROLLER |
+-------+-------+-------+-------+--------+-------+-------------------+
| CACHE |       | ALU   |       |REGISTER|       |
+-------+-------+-------+-------+--------+-------+
| BUS   |       |  BUS  |       |        |       |
+-------+-------+-------+-------+--------+-------+
| BANK  |       | CACHE | BUS   | BANK   |       |
+-------+-------+-------+-------+--------+-------+
|       |       |  BUS  |       |        |       |
+-------+-------+-------+-------+--------+-------+
|       |       |CONTROL|       |        |       |
+-------+-------+-------+-------+--------+-------+
```

- CONTROL asks CACHE for computation
- CACHE returns precomputed data to CONTROL

only if same instruction with same data is executed. Since this extra "compute" CACHE is client of that ALU, that alu does not ask this cache for the data (by default, but optionally disabled too).

---

When CPU does not have FPU, the driver handles software-mode floating-point logic using the ALU(s). This may require multiple ALUs to not lose too much performance. Efficiency depends on player skill level.