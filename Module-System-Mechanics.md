The CPU simulation runs on simple sets of rules that are applied to each module in the CPU in waves.

- for all modules: if central output is empty, then input is computable, take an input data from one of 4 connections from neighbor BUS(es), write it to an internal input register and clear the input. If central output is not empty, then do not take input.
- for all modules: (if input exists) take data from internal input register, compute it, write result to central output
- for all modules: if there is any central output data, find a path to send it and if path is not blocked (by data), write the result to there and clear the central output.

By completing a different loop for each phase, the CPU is simulated as a parallel device with all modules working independently & concurrently.

BUS module is different from other modules in communication:

- 4 internal input registers rotate clockwise
- if an internal input register is empty and if its aligned outer input register has data, then data is taken from there and outer input is cleared
- there is no central output, data exits the BUS only when an output is empty & aligned with the internal input register.
- every register has multiple channels: when one is not empty, next channel is selected for data transmission. This way, concurrent bidirectional data movement is possible. Otherwise a single channel is only enough to do in-order bidirectional communication. Also unidirectional bandwidth can be increased with multiple channels but it costs extra power, production cost and research.