# Updating a CLUT During Horizontal Blanking

**Publication:** WO 94/10677 A1

## Summary

This application updates a color lookup table during the nonvisible horizontal blanking interval between raster lines. It can replace a single selected entry, a sequence of entries, or the entire table, while the normal pixel stream continues to use the table during active display.

The same apparatus expands compact source pixel codes into display colors. Embodiments divide the table into two buffers whose outputs can be selected or combined, increasing palette flexibility and supporting additional pixel formats. Control and address-manipulation logic coordinates incoming update commands with the video timing so palette changes can take effect at line boundaries without producing visible partial updates.

## Key ideas

- Schedule palette writes in horizontal blanking rather than active video.
- Support both targeted and bulk table loading.
- Combine paired CLUT stores to expand the set of displayable colors or modes.

## Scope and significance

The claims address update timing, address and data paths, lookup expansion, and dual-buffer variants. This is the international family publication for the CLUT technology later represented by US 5,838,389.
