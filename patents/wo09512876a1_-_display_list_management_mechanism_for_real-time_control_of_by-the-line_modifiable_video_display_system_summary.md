# Display-List Management for a By-the-Line Modifiable Video System

**Publication:** WO 95/12876 A1

## Summary

This application manages video hardware whose source and color-processing state can change from one raster line to the next. Software expresses these changes as video line control blocks grouped into an ordered display list. Each block describes a band of the screen and the display-path parameters that apply to it.

A graphics-management layer creates the low-level structures from application requests and coordinates them with buffers into which new imagery is being rendered. List replacement and buffer state are synchronized to raster boundaries, allowing independent screen bands, palette changes, and source switches without CPU races during active scanout.

## Key ideas

- Encode scan-line ranges and their display controls in memory-resident blocks.
- Maintain a master list that video hardware consumes in raster order.
- Coordinate display-list and image-buffer changes at safe field or line boundaries.

## Scope and significance

The claims concern creating and managing the line-control list and integrating it with real-time image updates. This PCT publication belongs to the same family as US 5,502,462.
