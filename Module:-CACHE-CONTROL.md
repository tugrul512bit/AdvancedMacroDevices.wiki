This module has adjustable control logic that can:

- accept any or selected type of data request
- implement certain eviction policy (depending on skill level, still optionally enabled by player)
- check if it's BUS has CACHE BANK(s) connected, then search if required memory address exists in them
- if there is cache-hit, then serve data from CACHE BANK(s) through BUS
- if cache-miss, then transmit the memory request to RAM through BUS
- optionally prioritize certain BUS paths leading to CACHE BANK(s)