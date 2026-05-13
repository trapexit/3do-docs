# Method for Controlling a Spryte Rendering Processor

**Patent:** US 5,596,693

## Summary

This patent describes how software submits “sprytes”—source images mapped to destination quadrilaterals—to a dedicated rendering engine. The CPU constructs a linked list of spryte control blocks in memory. Each block identifies source data and packing format, destination position and edge increments, image-manipulation controls, and the next block to process.

After preparing the list, software writes the starting state to memory-mapped rendering registers. A write of dummy data to a designated address acts as the start command. The engine then fetches and traverses the control blocks autonomously, maps each source into the framebuffer, and follows links until a termination condition. The mechanism separates scene-description work from pixel generation and permits lists to encode a batch of heterogeneous rendering operations.

## Key ideas

- Package all state for one rendered object into a memory-resident control block.
- Chain blocks so the graphics engine can execute a display workload without per-object CPU intervention.
- Start processing through a small set of memory-mapped register writes and a command-address access.

## Scope and significance

The claims cover control-block contents, linked traversal, register setup, and the command used to launch rendering. The disclosure is a software/hardware submission protocol for the 3DO-style object renderer, not merely an algorithm for drawing a quadrilateral.
