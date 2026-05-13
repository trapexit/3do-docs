# Multi-Phase Filter / DAC

**Publication:** WO 95/19081 A1

## Summary

This application forms a higher-rate output from a sampled input by processing it through multiple phase-specific filters. Every subfilter sees the source sequence and updates at the source rate, but its output is associated with a different phase of the sample clock. Combining those staggered outputs creates a signal whose effective rate is at least the number of phases times the input rate.

The filter bank may feed a digital combiner or an analog summing/conversion stage, making the arrangement a polyphase interpolator or a hybrid digital/analog filter-DAC. The distribution of impulse-response coefficients across phases suppresses unwanted spectral replicas and reduces the burden on later analog filtering.

## Key ideas

- Partition an interpolation response among clock phases.
- Compute phase outputs in parallel at the slower input rate.
- Interleave or sum the results into a high-rate converted signal.

## Scope and significance

The claims cover the phased filters, clock generation, output combination, and variants using \(P\) filters to supply \(M\) phases. This is the international family publication associated with US 5,521,946.
