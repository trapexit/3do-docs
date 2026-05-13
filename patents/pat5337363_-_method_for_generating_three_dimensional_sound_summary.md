# Method for Generating Three-Dimensional Sound

**Patent:** US 5,337,363

## Summary

This patent synthesizes binaural audio cues for a sound-emitting object moving through three-dimensional space relative to a listener. A motion path is divided into segments over which the acoustic parameters can be treated as sufficiently stable. For each ear, the system resamples stored monaural sound to model propagation-time changes and Doppler shift, then applies position-dependent filtering and gain.

The processing models several perceptual effects together: interaural timing, head shadow, distance-dependent high-frequency loss and volume attenuation, and the ear's directional sensitivity near 7–8 kHz. Fractional sample positions are produced by interpolation. Optional reverberation signals can be added, while separate notch and low-pass filters and volume multipliers shape the left and right outputs. If a path segment changes too much for the approximation, it is subdivided.

## Key ideas

- Convert a moving source's geometry into separate left- and right-ear sampling ratios.
- Interpolate monaural samples to create Doppler and interaural timing cues without storing many pre-rendered sounds.
- Apply ear-specific filters, attenuation, and optional reverberation to convey azimuth, distance, and motion.

## Scope and significance

The claims focus on the segmented path calculation and the sequence of resampling, interpolation, filtering, reverberation, and gain operations. The result is a computational recipe for interactive spatial audio rather than a fixed recording technique.
