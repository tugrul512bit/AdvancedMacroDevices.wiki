Directly serves any request with a cache line. Request structure is made of:

- cache line number (cache controller later picks necessary lane from the fetched line)
- operation type (read/write/invalidate)
- operation data (for write/invalidation)

When a CACHE BANK receives an invalidation command for a cache-line, it means its own CACHE CONTROL module has received an invalidation command from another CACHE CONTROL module. Because when multiple caches exist, they need to inform each other after any "write" operation happens. Because writing makes old data invalid.

When a cache line is empty/invalid, CACHE BANK returns "invalid" data to CACHE CONTROL. This makes the CACHE CONTROL start searching for other CACHE CONTROL modules connected to its own BUSes. When the search is complete, the CACHE CONTROL either requests from RAM or just updates its own cache lines from any other CACHE CONTROL if they return a valid data. Because of this, writing is slower than reading but still faster than writing to RAM. Writing to RAM happens only when there is a dirty/edited data in a cache-line (belong to a different RAM address) and that cache-line is made invalid.

Asymmetric CACHE BANK placements around a CACHE CONTROL module causes non-equal latency to access different datas on RAM. Since traveling longer on more BUS modules cause extra latency, some data access patterns may have variable performance depending on data.