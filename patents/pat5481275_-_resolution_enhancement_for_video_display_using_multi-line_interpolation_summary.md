# Resolution Enhancement for Video Display Using Multi-Line Interpolation

**Patent:** US 5,481,275

## Summary

This patent expands low-resolution image data into a higher-resolution raster by interpolating across neighboring source lines and pixels. Adjacent low-resolution rows are stored in independently addressable memory banks so the image-processing unit can fetch the several samples needed for an output pixel in parallel. A distance-weighted calculation then produces each higher-resolution value.

The disclosure describes horizontal and vertical expansion, edge handling, source-to-destination coordinate relationships, and hardware pipelines for producing a 640-by-480-style display from a smaller stored image. Interpolation coefficients vary with the output pixel's fractional position. The design also coordinates video memory organization, an interpolation unit, and a display driver so expanded pixels can be generated at display rate without first materializing a full high-resolution frame.

## Key ideas

- Bank adjacent source rows separately to provide concurrent access to interpolation samples.
- Compute destination pixels from distance-weighted neighboring low-resolution pixels.
- Perform expansion in the display path, reducing stored frame size and memory bandwidth.

## Scope and significance

The claims address the banked-memory arrangement, sample extraction, weighted interpolation, and complete display apparatus. The invention makes a lower-resolution framebuffer appear smoother and denser while retaining the storage advantages of the source representation.
