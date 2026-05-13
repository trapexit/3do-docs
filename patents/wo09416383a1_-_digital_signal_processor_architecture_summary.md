# Digital Signal Processor Architecture

**Publication:** WO 94/16383 A1

## Summary

This application describes a compact, cyclic digital signal processor intended for real-time streams such as audio. A timer periodically resets the program counter to the first instruction, making a short program execute once per sample interval. The instruction/operand-fetch and computation sections are pipelined, with double operand buffers that accept early operands and transfer a complete set only when the last operand and computation unit are ready.

The processor exchanges streaming data through RAM locations associated with FIFOs. Reading a mapped location can cause a controller to refill it from an input FIFO; writing can forward the value to an output FIFO. The instruction set includes write-back controls, branch-from behavior, register addressing, an “invisible move,” and an operand mask. Together these features reduce explicit data-movement instructions and sustain one arithmetic schedule repeatedly.

## Key ideas

- Use a timer-driven program restart to implement deterministic sample-period loops.
- Decouple operand arrival from execution with a two-stage ready-aware buffer.
- Present FIFO I/O through ordinary RAM addresses with automatic refill and drain.

## Scope and significance

The claims cover the cyclic control, buffering, memory/FIFO interface, and specialized instruction behaviors that cooperate to form the DSP architecture.
