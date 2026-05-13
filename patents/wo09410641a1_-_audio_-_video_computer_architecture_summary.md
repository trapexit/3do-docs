# Audio/Video Computer Architecture

**Publication:** WO 94/10641 A1

## Summary

This application describes the core organization of a consumer multimedia computer in which specialized audio and graphics processors, rather than the CPU, perform the bandwidth-intensive media work. System memory is shared loosely with the CPU. A DMA-driven “spryte” engine renders and manipulates graphics with higher bus priority, and an audio processor similarly fetches samples independently.

Images remain compressed in memory by both bits per pixel and pixels per frame. During scanout, the video path reads memory through serial ports, decompresses and interpolates the data to a full display raster, and expands it toward 24-bit color. Control commands embedded in the display stream can change color lookup tables and other video parameters exactly at pixel, line, field, or frame boundaries. The architecture also integrates expansion, player-bus, CD-ROM, and external audio/video interfaces.

## Key ideas

- Give autonomous media engines prioritized DMA access to shared memory.
- Store and render compressed graphics, expanding them only in the display path.
- Carry raster-synchronized control information through the same path as pixels.

## Scope and significance

The application ties together the memory, bus arbitration, graphics, audio, decompression, and I/O subsystems into a complete real-time multimedia architecture.
