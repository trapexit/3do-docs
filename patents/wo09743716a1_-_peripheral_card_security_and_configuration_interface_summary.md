# Peripheral-Card Security and Configuration Interface

**Publication:** WO 97/43716 A1

## Summary

This application authenticates plug-in cards for a home-entertainment system while also supporting card configuration through a very small interface. Card circuitry generates a serial security bitstream that the base unit checks during normal operation. The card may also contain a ROM whose software or configuration data must be downloaded to the base system.

One signal pin is reused for both purposes. While the base system asserts reset, the line carries ROM-download data. Once reset is released, the same line carries the authentication stream. The mechanism works with cards that contain downloadable software and with simpler cards that only need to prove they are authorized.

## Key ideas

- Generate an operating-time authentication sequence on the peripheral card.
- Download card ROM contents over the same serial signal used for authentication.
- Select the line's role using the already available reset state.

## Scope and significance

The claims cover the shared signal, reset-dependent multiplexing, card ROM, security generator, and verification by the host. The design adds configuration and anti-cloning checks without expanding the connector by separate data and security pins.
