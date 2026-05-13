# Display-List Management for a By-the-Line Modifiable Video System

**Patent:** US 5,502,462

## Summary

This patent manages a raster display whose color and source parameters may change on individual scan lines while new imagery is being rendered into displayable buffers. Software builds a display list from video line control blocks. Each block describes a vertical region and the controls to apply there, such as source addresses, color lookup behavior, or other display-path settings.

A graphics-management layer converts application-level instructions into a master list, tracks current and previous image lines, and arranges updates so the video hardware sees a coherent list at the required field boundary. The approach supports bands of differently controlled imagery, double-buffer-style rendering, and synchronization of control changes with the raster rather than relying on CPU timing during active display.

## Key ideas

- Represent line-specific display state as linked or ordered video line control blocks.
- Generate and update the active display list while coordinating rendered image buffers.
- Apply changes at line and field boundaries for deterministic real-time output.

## Scope and significance

The claims focus on constructing, managing, and switching the control structures that drive line-by-line display modification. This separates high-level graphics activity from the timing-critical video scanout mechanism.
