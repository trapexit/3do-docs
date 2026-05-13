# Amplitude Adaptive Filter

**Patent:** US 5,488,576

## Summary

This patent implements a desired digital filter as the sum of at least two component filters while preventing the output from exceeding a permitted amplitude range. One “safe” component has a response guaranteed to remain compliant. A second component supplies the difference between the safe response and the desired overall response.

During normal operation, corresponding outputs from the components are added, yielding the intended transfer function. A comparator tests the combined sample against upper and lower thresholds. When the sum would overshoot or undershoot, the system emits only the safe component's output for that sample. Thus, frequency response is degraded only at moments when full filtering would create an illegal or visibly undesirable transient.

## Key ideas

- Decompose a desired filter into a compliant base filter and a residual correction filter.
- Select the full sum when it remains within bounds.
- Fall back sample-by-sample to the guaranteed-safe output when the sum crosses a threshold.

## Scope and significance

The claims encompass two-or-more-filter implementations, threshold detection, switching, and particular video-filter realizations. The technique is aimed at controlling ringing around sharp transitions while preserving the desired response over most of the signal.
