# Detecting and Modifying Dither and Vertical-Stripe Image Patterns

**Publication:** WO 96/37860 A1

## Summary

This application reduces luma/chroma crosstalk when CD+G graphics are displayed through an NTSC encoder. Alternating pixel colors in dither or vertical-stripe patterns can place strong energy near the color subcarrier, causing false color or luminance artifacts after composite encoding.

The system examines the color-index matrix of each CD+G tile and recognizes specified alternating patterns over all or part of the tile. When a troublesome pattern is found, it averages the involved pixel colors and substitutes the averaged value for the alternating values. Pattern recognition can be restricted by geometry and color relationships so ordinary detail is left unchanged.

## Key ideas

- Detect tile-level pixel alternation known to provoke composite-video crosstalk.
- Compute a representative averaged color from the alternating entries.
- Replace only detected dither or stripe regions before NTSC encoding.

## Scope and significance

The claims cover pattern detection, averaging and substitution, CD+G tile processing, and corresponding apparatus. The method deliberately sacrifices problematic high-frequency chroma detail to produce a cleaner composite display.
