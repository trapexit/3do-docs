# Video Display System with By-the-Line and By-the-Pixel Modification

**Publication:** WO 96/36037 A1

## Summary

This application describes a raster display path whose output can be modified at two granularities. Line-level control records establish state for a scan-line range, while pixel-associated control information can alter processing within a line. Image values and their controls are stored in memory and consumed together by the video hardware.

The arrangement lets the display system change source addressing, color interpretation, lookup-table behavior, blending, or related parameters at precisely defined raster positions. Because controls travel in memory structures interpreted by the scanout hardware, applications do not need to race the beam with CPU register writes. Line-level settings handle broad regions efficiently, while pixel-level selectors supply local variation.

## Key ideas

- Associate raster regions and individual pixels with display-processing controls.
- Fetch image and control streams from memory under video timing.
- Combine coarse line state with fine pixel state in one real-time pipeline.

## Scope and significance

The claims cover the stored image/control organization and apparatus that applies modifications on line and pixel boundaries. The system generalizes the line-list approach to provide tightly synchronized local display effects.
