# Method for Generating Three-Dimensional Sound

**Publication:** WO 94/10815 A1

## Summary

This application creates binaural output for a virtual sound source moving relative to a listener. It divides the motion into manageable segments and derives different left- and right-ear sample timing, filter, and gain parameters from each segment's geometry.

Resampling and interpolation model travel-time changes, Doppler shift, and interaural delay. Ear-specific low-pass and notch filtering approximate head shadow, distance-dependent spectral loss, and directional sensitivity around 7–8 kHz. Independent gains express distance and side-to-side level differences, and optional reverberation can be mixed into each channel. Segments are subdivided when their changing geometry would make one set of parameters insufficiently accurate.

## Key ideas

- Convert source motion into ear-specific resampling ratios and fractional-sample interpolation.
- Combine timing cues with directional spectral shaping and attenuation.
- Produce interactive spatial cues from one stored monaural source.

## Scope and significance

The claims cover the path segmentation and coordinated sample generation, filtering, reverberation, and volume processing. This is the international family publication for US 5,337,363.
