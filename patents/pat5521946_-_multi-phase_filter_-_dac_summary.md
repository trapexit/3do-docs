# Multi-Phase Filter / DAC

**Patent:** US 5,521,946

## Summary

This patent raises the effective output sample rate of a sampled signal by using multiple filter paths driven on different clock phases. Each of \(M\) digital filters receives the same input stream but has a phase-specific impulse response. Although each path updates at the original sampling frequency, their outputs occur at staggered times and are combined into a stream running at least \(M\) times faster.

Alternative embodiments use \(P\) filter computations to generate \(M\) phased outputs and combine them in analog or digital form. The architecture can therefore be regarded as an interpolating polyphase filter joined to a digital-to-analog conversion stage. By distributing the work among phases, it suppresses spectral images and eases the requirements placed on a following analog reconstruction filter.

## Key ideas

- Split an interpolation filter into phase-specific subfilters.
- Stagger subfilter updates across the input sample-clock period.
- Combine the phased results into a higher-rate output or directly into a hybrid filter/DAC.

## Scope and significance

The claims cover the filter bank, phase generator, combining circuitry, and corresponding method. The design is useful for economical high-quality audio or communications conversion from a comparatively low-rate digital source.
