# Resolution Enhancement Using Multi-Line Interpolation

**Publication:** WO 94/10679 A1

## Summary

This application produces a higher-resolution display from a lower-resolution stored image by interpolating across more than one source line. Adjacent low-resolution rows reside in separate, independently addressed memory banks. The image-processing unit can therefore obtain the neighboring samples needed for an output pixel concurrently and combine them with weights based on spatial distance.

The disclosure covers horizontal and vertical coordinate generation, the choice of nearby samples, border behavior, and a pipelined display path. Expanded pixels are generated as the raster is scanned, so the system does not need to store a second full-size high-resolution framebuffer. This saves memory capacity and bandwidth while smoothing the visible image.

## Key ideas

- Interleave adjacent source lines across memory banks for parallel reads.
- Derive each destination pixel from distance-weighted neighboring source pixels.
- Expand on scanout rather than precompute and store the enlarged frame.

## Scope and significance

The claims encompass the banked storage, extraction of multiple low-resolution samples, weighted interpolation, and resulting display system. It is the PCT-family disclosure corresponding to US 5,481,275.
