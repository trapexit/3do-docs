# Zone Data Streaming for a Three-Dimensional Video Environment

**Publication:** WO 96/21202 A1

## Summary

This application permits continuous presentation of an interactive environment whose complete audio/video data exceeds available memory. The environment is partitioned into zones and smaller subzones. Neighboring zones share a transition subzone, so the user's location indicates the likely destination before the transition is complete.

On entry into an overlap, the system begins loading the destination zone while continuing to present data already resident for the current and shared areas. Once the user leaves the overlap, the new zone is ready and obsolete data can be reclaimed. Zone topology therefore supplies both the logical organization of the world and the time window needed to hide storage latency.

## Key ideas

- Divide a large program into memory-sized spatial data packages.
- Share subzones between adjacent packages to make movement predictive.
- Load the next package while the user traverses the shared region.

## Scope and significance

The claims cover the overlapping-zone data structure, location/transition detection, and responsive loading. This is the international family disclosure corresponding to US 5,577,180; the PDF filename's “demensional” spelling is retained only in the filename.
