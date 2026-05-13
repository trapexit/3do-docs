# Real-Time Decompression and Post-Decompress Manipulation

**Publication:** WO 96/09618 A1

## Summary

This application connects a full-motion-video decoder to a real-time graphics processor so decoded frames can undergo interactive geometric and color transformations before display. An adapter accepts the decoder's playback format and converts it into the range, dimensions, and pixel representation expected by the downstream graphics system.

The adapter includes a range-expansion stage that removes unused code space such as the “dead” ranges in CCIR-601-style video, a programmable horizontal resampler that changes pixels per line, and a clip-and-dither stage that changes bits per pixel while applying a selected dither pattern. Once adapted, the decompressed stream can be scaled, warped, remapped, or combined with interactive graphics without first performing an expensive software conversion.

## Key ideas

- Insert a format adapter between a conventional video decoder and an interactive rendering pipeline.
- Expand legal-range video levels and resample line width under program control.
- Clip and dither to the renderer's pixel depth while preserving real-time throughput.

## Scope and significance

The claims cover the complete decoder/adapter/graphics path and the individual range, resampling, and dithering operations. The design turns decoded video into a first-class manipulable graphics source.
