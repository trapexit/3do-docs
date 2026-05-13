# Multiple-Sequence MPEG Decoder and Control Process

**Publication:** WO 96/36178 A1

## Summary

This application describes a configurable MPEG decoder that can process more than one encoded sequence while sharing decoding hardware and system memory. Control software extracts sequence and picture parameters, quantization information, and macroblock data, then configures parsing, inverse quantization, motion handling, and other decoder stages for the sequence being processed.

The controller determines a legal decode order for macroblocks and pictures, supplies encoded units to the configured pipeline, combines reconstructed image data with motion-compensated reference information, and stores the results in shared memory. By preserving sequence-specific state and scheduling work explicitly, the apparatus can switch among encoded streams or decode multiple sequences without dedicating a complete fixed decoder to each one.

## Key ideas

- Separate MPEG syntax/parameter extraction from configurable decode hardware.
- Reconfigure parsing and inverse quantization according to the active sequence.
- Schedule macroblocks and reference-frame operations through common memory and processing resources.

## Scope and significance

The claims cover the control process, configurable parsing and inverse-quantization stages, decode ordering, motion-vector combination, and memory storage. The objective is flexible reuse of an MPEG datapath across heterogeneous streams.
