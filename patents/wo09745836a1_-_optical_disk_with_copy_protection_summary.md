# Optical Disk with Copy Protection

**Publication:** WO 97/45836 A1

## Summary

This application defines optical-disc formats and corresponding recording and reading equipment that distinguish authorized pressed media from ordinary copies. One technique arranges recorded bit indications so the nominal spiral track has a deliberate radial wobble with concentrated energy at a predefined fraction of the channel-clock frequency. A reader measures the wobble spectrum and treats the expected relationship as evidence of authenticity.

A second technique varies channel-clock frequency across the disc. The disc stores the expected number of channel-clock cycles along a designated test segment, optionally with a pointer to that segment. The reader locates the region, measures it, and compares the result with the recorded expectation. A copier that reproduces logical user data but not the controlled physical mastering variation will fail the test.

## Key ideas

- Encode authentication in physical track geometry or channel timing rather than ordinary files.
- Measure a characteristic wobble frequency or a test segment's clock-cycle count.
- Bind stored verification data to a physical property difficult for commodity recorders to reproduce.

## Scope and significance

The claims cover protected media, mastering/recording apparatus, authenticating readers, and both physical signatures. The approach makes bit-for-bit content copying insufficient to create a disc accepted as genuine.
