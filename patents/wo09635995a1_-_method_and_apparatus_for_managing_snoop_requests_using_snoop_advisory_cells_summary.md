# Managing Snoop Requests Using Snoop Advisory Cells

**Publication:** WO 96/35995 A1

## Summary

This application reduces unnecessary cache-snoop traffic in a shared-memory system. External snoop-management circuitry maintains one advisory bit for each page of physical address space. When the processor fills a cache line with intent to modify it, the corresponding page bit is set to “snoop yes.”

When another bus master accesses memory, the circuitry checks only the page's advisory bit. It sends a snoop request to the processor if that page may contain modified cached data; otherwise it permits the access without a pointless cache lookup. Periodically, the processor writes modified lines back and/or invalidates its cache, after which the advisory cells are cleared. The page-level map is conservative: it may request extra snoops, but it must not omit a snoop for a potentially dirty page.

## Key ideas

- Track possible dirty-cache ownership at page granularity outside the CPU.
- Gate snoop requests using a fast advisory lookup on each non-CPU access.
- Reestablish a clean baseline through recurrent cache synchronization and bit clearing.

## Scope and significance

The claims cover setting, consulting, and clearing the advisory cells and their integration with cache and bus control. The mechanism trades a small coarse bitmap for reduced processor and bus interference.
