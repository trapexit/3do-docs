# Communicating and Decoding a Value over a Transmission Medium

**Patent:** US 5,617,506

## Summary

This patent presents a two-to-one digital-audio compression method that adaptively chooses between coding a sample as an absolute value and coding its difference from the previously reconstructed sample. A 16-bit source sample and its delta are each passed through a nonlinear companding map, principally a signed square-root transform, to form candidate 8-bit representations.

The encoder tests rounded-up and rounded-down candidates from both modes by decoding them locally and comparing each reconstruction with the original sample. It transmits the candidate with the smallest error. The least significant bit identifies the mode: one parity of 8-bit code denotes an exact sample and the other denotes a delta. The decoder applies the inverse nonlinear mapping and, for a delta code, adds the result to the previous reconstruction.

## Key ideas

- Combine nonlinear amplitude companding with adaptive absolute/differential coding.
- Make the coding decision against locally reconstructed values to account for quantization and predictor drift.
- Embed the absolute-versus-delta selector in the compressed code's low bit.

## Scope and significance

The claims generalize the technique to discrete transmission spaces, alternative powers, candidate rounding choices, encoding, and inverse decoding. The design obtains compact audio samples with simple arithmetic and no separate mode side channel.
