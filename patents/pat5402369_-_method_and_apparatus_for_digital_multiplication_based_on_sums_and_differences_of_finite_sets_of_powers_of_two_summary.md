# Digital Multiplication Using Sums and Differences of Powers of Two

**Patent:** US 5,402,369

## Summary

This patent implements digital multiplication by decomposing a multiplier into a controlled sum or difference of shifted copies of the multiplicand. Each term is either zero or the multiplicand multiplied by a power of two, so barrel shifters produce the partial terms and adder/subtractor units combine them. A mapping unit translates multiplier bits into the shift, sign, and selection controls needed by the datapath.

The disclosure observes that a conventional binary expansion is not the only useful representation: signed sums and differences can reduce the number or complexity of partial products. It presents architectures for different operand widths, sign handling, mapping tables, and cascaded arithmetic stages. The resulting transfer function is equivalent to an ordinary \(n\)-bit by \(m\)-bit multiplier even though the hardware is organized around shifts and adds.

## Key ideas

- Represent constants or multiplier values as finite signed sets of powers of two.
- Generate partial products with shifts instead of a full array of bit-level multipliers.
- Use a mapper to coordinate term selection, shift amount, and add/subtract polarity.

## Scope and significance

The claims cover both the multiplication method and mapped hardware organizations, including multiple shifters and combining stages. The design is particularly relevant to signal-processing datapaths where silicon area, regularity, or fast constant multiplication matters.
