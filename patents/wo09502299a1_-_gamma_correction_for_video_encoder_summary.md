# Gamma Correction for a Video Encoder

**Publication:** WO 95/02299 A1

## Summary

This application implements digital gamma correction in limited chip area by dividing the input range into ratio-spaced segments. RGB inputs are normalized into one standard segment, transformed by circuitry that only approximates the gamma curve over that interval, and scaled back to the segment from which they came.

A priority encoder and shifter can normalize a binary value by moving its highest set bit to a fixed position. The standard-segment transform is principally linear and may include an additional nonlinear correction. A segment-dependent demapper restores output magnitude, while the lowest values may use a separate linear rule. One shared transform thus replaces a large full-range lookup or arithmetic implementation.

## Key ideas

- Normalize multiple geometric input intervals into the same high-order range.
- Perform one compact approximation of the gamma function.
- Demap the corrected result using only the original interval's scale.

## Scope and significance

The claims cover segment definition, map/transform/demap processing, and associated encoder, shift, correction, and scaling hardware. This is the PCT-family disclosure related to US 5,408,267.
