# Method for Controlling a Spryte Rendering Processor

**Publication:** WO 94/10642 A1

## Summary

This international application discloses a command-submission model for a dedicated spryte renderer. Software constructs linked spryte control blocks in system memory. Each block supplies a source pointer and packing mode, destination quadrilateral geometry and increments, rendering controls, and a link to further work.

The processor is initialized through memory-mapped registers and launched by writing dummy data to a specially decoded command address. It then retrieves the list by DMA and renders the objects into a display buffer without requiring the CPU to issue a command for every pixel or every object. Different source encodings and image operations may be mixed in one list.

## Key ideas

- Treat memory-resident control blocks as the renderer's instruction stream.
- Batch multiple objects by linking their state records.
- Launch autonomous traversal through a compact memory-mapped control protocol.

## Scope and significance

The claims concern preparation and traversal of the linked controls, the fields that govern mapping and manipulation, and the start mechanism. This is the PCT-family disclosure corresponding to the later US 5,596,693 patent in this directory.
