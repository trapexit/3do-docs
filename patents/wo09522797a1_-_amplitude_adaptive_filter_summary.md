# Amplitude Adaptive Filter

**Publication:** WO 95/22797 A1

## Summary

This application prevents ringing or other transient excursions from pushing a filtered signal outside a defined compliance range. It decomposes the desired transfer function into a safe base filter, whose output is always compliant, and a residual filter representing the difference between that base response and the full desired response.

Normally the two filter outputs are summed, recreating the target response. For each sample, threshold logic tests the sum. If it would exceed the upper or lower bound, the apparatus substitutes only the safe filter's output. Consequently the signal loses some frequency-response accuracy only on samples where the alternative would violate amplitude limits.

## Key ideas

- Build a desired response from guaranteed-safe and corrective components.
- Monitor the prospective combined output sample by sample.
- Suppress the corrective component only during threshold violations.

## Scope and significance

The claims cover the component filters, comparator and switching logic, multiple-filter extensions, and associated method. This is the international family disclosure corresponding to US 5,488,576.
