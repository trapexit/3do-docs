# Expansion Bus

**Publication:** WO 94/16382 A1

## Summary

This application provides automatic identification of multiple peripherals connected in a daisy chain. The host asserts a start signal to all devices and then broadcasts a sequence of pulses. A transition propagates from the first device to each subsequent device, advancing one link in response to successive pulses.

Each peripheral counts how many pulses occur between the start indication and receipt of the propagated transition. That count becomes its unique identification code. The method avoids factory-set addresses, separate select wires, or configuration switches, and it naturally assigns identifiers according to physical order in the chain. The broader bus disclosure uses those identifiers for communication with expansion devices.

## Key ideas

- Broadcast a common reset/start event and a countable pulse train.
- Propagate an enable transition sequentially through chained peripherals.
- Derive a unique local address from the pulse count observed before enable arrives.

## Scope and significance

The claims cover the assignment procedure, the device logic that counts and propagates, and the resulting expansion-bus apparatus. It offers plug-and-play enumeration with minimal signaling and simple peripheral hardware.
