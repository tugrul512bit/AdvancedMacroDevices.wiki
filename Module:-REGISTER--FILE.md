Register file tech is unlocked at start of game for any player class. Register file is used for temporary data store for many algorithms. Registers have pros and cons against CACHE CONTROLLER & RAM:

Pros:
- they have no complex indexing/caching operations but a simple multiplexing logic to choose any. This makes zero latency in itself but this game has variable bus latency to add when player does not connect a module directly to REGISTER FILE but through a BUS. Luckily, BUS can be configured to work at 2x,3x,.. frequency to reduce total latency (at the cost of increased power & production cost)
- they can bring a unit-size of data instead of whole lines of datas like cache. This benefits many algorithms.
- power consumption per data retrieved is very low

Cons:

- only 1,2,4,8,..,128 registers per REGISTER FILE, not area-efficient
- only static indexing can be used in assembly code like this: reg[3], reg[400], not reg[i]
- out of order execution requires extra contexts with their own renamed register sets, multiple threads require their own register sets, branch predictors require extra context registers. Just 1 register can't do any of these alone.