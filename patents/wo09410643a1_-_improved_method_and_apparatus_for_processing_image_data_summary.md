# Improved Method and Apparatus for Processing Image Data

**Publication:** WO 94/10643 A1

## Summary

This application describes parallel processing of red, green, and blue image components to create real-time effects including shadows, highlights, tinting, filtering, and colored reflections. Each color channel has an independently controllable arithmetic path. The paths may all use the same intensity factor or may apply different operations and scales to each component.

Multiplexers choose among pixel components, constants, and control inputs, and one signal can control the transformation of another. Because the controls can change for each pixel, a single streaming datapath can implement blending-like operations, lighting, color modulation, and other effects without repeatedly reading and writing the frame buffer.

## Key ideas

- Use three coordinated but independently programmable color-processing paths.
- Select between common luminance scaling and per-channel color effects.
- Allow auxiliary or pixel-derived values to modulate other signal components at pixel rate.

## Scope and significance

The claims cover the RGB processing structure, selectable operands and functions, cross-signal control, and real-time per-pixel changes. It is the international family disclosure associated with US 5,572,235.
