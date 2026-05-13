# Method and Apparatus for Processing Image Data

**Patent:** US 5,572,235

## Summary

This patent provides a per-pixel color-processing datapath for effects such as shading, highlights, colored reflections, tinting, and filtering. Red, green, and blue components pass through independent processing units, allowing either uniform intensity adjustment or different transformations for each channel.

The units can select and combine incoming color values, constants, and control values. One signal may modulate the treatment of another, enabling effects such as alpha-like blending, colorization, or lighting without a separate rendering pass. Control information can change for every pixel, so a stream can switch operations and coefficients as it is processed. The disclosure emphasizes arithmetic and multiplexing structures that perform these operations at real-time video rates.

## Key ideas

- Process RGB channels in parallel with independently controllable arithmetic.
- Choose homogeneous or channel-specific scaling and combination.
- Permit pixel data or auxiliary control data to govern the transformation of other pixel components.

## Scope and significance

The claims cover the multi-channel apparatus, selectable operand sources, per-pixel controls, and cross-component modulation. In the 3DO graphics context, this is a compact hardware foundation for many visual effects applied during rendering or display.
