Only unlocked with out-of-order execution technology. It allows reordering of independently running in-flight instructions before committing to architectural state of CPU as an in-order result.

Having multiple in-flight instructions increases instructions executed per cycle. It takes at least several cycles for an instruction to complete so this time can be used for fetching, decoding and executing independent instructions at the same time.

Each core of CPU can have only one REORDER BUFFER. It manages lifetime states of each instruction from fetching to retiring.