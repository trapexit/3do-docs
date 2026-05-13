# Gamma Correction by Mapping, Transforming, and Demapping

**Patent:** US 5,408,267

## Summary

This patent reduces the hardware needed for digital gamma correction. Instead of implementing the nonlinear transfer curve across the entire RGB input range, it divides that range into ratio-scaled segments. An input is normalized into a common “standard” segment, corrected there by shared circuitry, and then scaled back into its original segment.

For a binary implementation, a priority encoder finds the highest set bit and left-shifts the value into the upper half of the numeric range. The normalized value is processed by a linear approximation, optionally supplemented by a nonlinear correction term. Demapping uses a scale factor determined by the original segment. The smallest input region can use a separate linear approximation, avoiding excessive normalization at very low values.

## Key ideas

- Exploit the self-similar scaling of a gamma curve across ratio-spaced input segments.
- Reuse one compact correction circuit after normalizing each input into a standard interval.
- Restore output magnitude with segment-dependent demapping.

## Scope and significance

The claims cover the segmenting, mapping, correction, and demapping sequence as well as corresponding encoder, shifter, transform, and scaling circuitry. The technique targets video encoders where acceptable gamma accuracy must fit into a small chip area.
