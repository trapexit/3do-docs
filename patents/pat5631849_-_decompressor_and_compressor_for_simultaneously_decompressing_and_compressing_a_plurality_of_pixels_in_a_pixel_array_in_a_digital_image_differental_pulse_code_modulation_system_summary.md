# Parallel DPCM Compression and Decompression of Image Pixels

**Patent:** US 5,631,849

## Summary

This patent accelerates two-dimensional differential pulse-code modulation by processing several image pixels in one cycle. The selected pixels lie on a diagonal of the image array, an ordering that lets their predictions depend on already available neighboring values without creating an immediate dependency between pixels processed in parallel.

For decompression, storage supplies a quantized error for each selected pixel, while parallel predictor logic derives a predicted value using at least a second-order, two-dimensional neighborhood. Adding error and prediction produces several reconstructed pixels simultaneously. The compressor uses a matching predictor, computes and quantizes errors, and also reconstructs the pixels internally so future predictions follow the same state that the decoder will use. Counters, gates, and row storage sequence the diagonal wavefront across the image.

## Key ideas

- Traverse the pixel array diagonally to expose parallelism in a neighborhood-based predictor.
- Use multiple predictor/error paths to reconstruct several pixels per cycle.
- Mirror reconstruction inside the encoder to prevent encoder/decoder prediction mismatch.

## Scope and significance

The claims cover both parallel compression and decompression, diagonal pixel selection, error storage, and multidimensional prediction. The architecture increases image-codec throughput while retaining predictive compression.
