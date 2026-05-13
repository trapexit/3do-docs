# Spryte Rendering with Improved Corner and Polygon-Paint Engines

**Publication:** WO 94/10644 A1

## Summary

This application improves the hardware that maps a source image onto a destination quadrilateral. Its general strategy is to recognize cases where a full calculation will not affect the eventual output and to stop or bypass that work early.

In the corner engine, delta accumulation is split into more- and less-significant portions. The more-significant portion need not be rewritten when adding a small delta to the low portion produces no carry, reducing work on the common path. In the polygon painter, a fast condition-recognition unit called “Munkee” runs alongside the more general region calculator called “Regis.” Munkee detects input regions that will ultimately paint either no destination pixel or exactly one pixel; it cancels the longer calculation and directly emits the one-pixel command when appropriate, freeing Regis for new work.

## Key ideas

- Avoid updating high-order accumulator state when the low-order addition cannot affect it.
- Detect empty and single-pixel polygon spans before completing general region calculations.
- Run fast exceptional-case recognition beside a fully capable but slower painter.

## Scope and significance

The claims cover the split delta-summing apparatus and the cooperating fast/slow polygon-paint engines. Both optimizations increase renderer throughput by eliminating operations whose results can be predicted early.
