# Updating a CLUT During Horizontal Blanking

**Patent:** US 5,838,389

## Summary

This patent updates a color lookup table (CLUT) without disturbing visible raster output. New table addresses and color data are supplied during horizontal blanking, the interval between displayed scan lines. The update mechanism can alter one selected entry, a range, or the complete table while ordinary pixel lookups continue during active video.

The disclosure also describes expanding compact pixel codes into wider color values and organizing the CLUT as two buffers. Their outputs can be selected or combined to enlarge the available palette and support special display modes. Address manipulation and update-control circuitry coordinate pixel lookup, table loading, and blanking timing so palette changes can be synchronized to particular lines.

## Key ideas

- Reserve horizontal blanking time for palette writes.
- Permit selective or bulk CLUT changes while maintaining uninterrupted active-line lookup.
- Use paired table storage and output combination to provide additional color flexibility.

## Scope and significance

The claims address the update timing, addressing, data expansion, dual-buffer organizations, and corresponding method. The technique enables raster-synchronous palette animation and line-specific color state without visible write artifacts.
