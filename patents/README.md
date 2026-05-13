# 3DO Patent Summaries

This directory collects patent publications associated with 3DO technology. Each entry links to the source PDF and a plain-language technical summary. Closely related US and PCT publications are retained as separate entries because they are separate files; their summaries identify family relationships or publication-stage differences where relevant.

## US Patents and Applications

### US 2003/0195907 A1 — Fast Approximation to Spherical Linear Interpolation

[PDF](pat20030195907_-_fast_approximation_to_the_spherical_linear_interpolation_function.pdf) · [Full summary](pat20030195907_-_fast_approximation_to_the_spherical_linear_interpolation_function_summary.md)

This application accelerates quaternion Slerp by replacing its expensive trigonometric endpoint weights with bivariate polynomial approximations. It multiplies the beginning and ending quaternions by their respective approximated weights and adds them, preserving smooth orientation interpolation with a multiply-and-add workload suited to real-time animation.

### US 5,337,363 — Three-Dimensional Sound

[PDF](pat5337363_-_method_for_generating_three_dimensional_sound.pdf) · [Full summary](pat5337363_-_method_for_generating_three_dimensional_sound_summary.md)

This patent generates binaural audio for a moving virtual source by converting segmented motion geometry into separate left- and right-ear resampling, filter, and gain controls. Fractional interpolation, Doppler and interaural timing, head shadow, distance loss, directional filtering, and optional reverberation cooperate to create spatial cues from monaural source samples.

### US 5,402,369 — Digital Multiplication Using Powers of Two

[PDF](pat5402369_-_method_and_apparatus_for_digital_multiplication_based_on_sums_and_differences_of_finite_sets_of_powers_of_two.pdf) · [Full summary](pat5402369_-_method_and_apparatus_for_digital_multiplication_based_on_sums_and_differences_of_finite_sets_of_powers_of_two_summary.md)

This patent implements multiplication as mapped sums and differences of shifted copies of a multiplicand. Barrel shifters form power-of-two terms, a control mapper chooses their shifts and signs, and adder/subtractor stages combine them into a result equivalent to a conventional multiplier with a datapath attractive for signal-processing hardware.

### US 5,408,267 — Gamma Correction by Mapping and Demapping

[PDF](pat5408267_-_method_and_apparatus_for_gamma_correction_by_mapping_transforming_and_demapping.pdf) · [Full summary](pat5408267_-_method_and_apparatus_for_gamma_correction_by_mapping_transforming_and_demapping_summary.md)

This patent divides the gamma-transfer input range into ratio-scaled segments, normalizes each RGB input into one standard interval, applies a shared compact correction there, and scales the result back. Priority encoding, shifting, a mostly linear transform, and segment-dependent demapping approximate a full nonlinear curve in substantially less video-encoder hardware.

### US 5,481,275 — Multi-Line Video Interpolation

[PDF](pat5481275_-_resolution_enhancement_for_video_display_using_multi-line_interpolation.pdf) · [Full summary](pat5481275_-_resolution_enhancement_for_video_display_using_multi-line_interpolation_summary.md)

This patent expands a low-resolution image during scanout by storing adjacent source rows in separate memory banks, fetching neighboring pixels concurrently, and generating destination pixels with distance-weighted interpolation. The on-the-fly pipeline improves apparent horizontal and vertical resolution without storing a second full high-resolution framebuffer.

### US 5,488,576 — Amplitude Adaptive Filter

[PDF](pat5488576_-_amplitude_adaptive_filter.pdf) · [Full summary](pat5488576_-_amplitude_adaptive_filter_summary.md)

This patent decomposes a desired digital filter into a guaranteed-compliant base response and a residual correction response. It normally outputs their sum, but when threshold logic predicts an overshoot or undershoot it emits only the safe component, sacrificing response accuracy solely on samples that would otherwise leave the allowed amplitude range.

### US 5,502,462 — By-the-Line Display-List Management

[PDF](pat5502462_-_display_list_management_mechanism_for_real-time_control_of_by-the-line_modifiable_video_display_system.pdf) · [Full summary](pat5502462_-_display_list_management_mechanism_for_real-time_control_of_by-the-line_modifiable_video_display_system_summary.md)

This patent represents line-specific raster controls as ordered video line control blocks and manages them alongside buffers receiving newly rendered imagery. By synchronizing list and buffer changes with line and field boundaries, it enables deterministic bands, palette changes, and source switches without timing-critical CPU register writes.

### US 5,521,946 — Multi-Phase Filter / DAC

[PDF](pat5521946_-_multi-phase_filter_-_dac.pdf) · [Full summary](pat5521946_-_multi-phase_filter_-_dac_summary.md)

This patent divides an interpolation filter into phase-specific paths that all operate at the input sample rate but produce staggered outputs. Combining the phases yields a stream at a multiple of the source rate, providing an efficient polyphase filter and hybrid digital/analog conversion architecture that eases reconstruction-filter requirements.

### US 5,572,235 — Image-Data Processing

[PDF](pat5572235_-_method_and_apparatus_for_processing_image_data.pdf) · [Full summary](pat5572235_-_method_and_apparatus_for_processing_image_data_summary.md)

This patent processes red, green, and blue components in parallel, with independently selectable operands, scales, and controls that may change for every pixel. The streaming arithmetic can implement shading, highlights, tinting, colored reflections, filtering, and cross-component modulation without separate framebuffer passes.

### US 5,577,180 — Zone Data Streaming

[PDF](pat5577180_-_zone_data_streaming_for_3-dimensional_video_environment.pdf) · [Full summary](pat5577180_-_zone_data_streaming_for_3-dimensional_video_environment_summary.md)

This patent partitions an interactive world too large for memory into overlapping zones and subzones. Entering a shared transition region predicts the user's destination and supplies time to stream its imagery and audio while the current region remains presentable, hiding storage latency during continuous navigation.

### US 5,596,693 — Controlling a Spryte Renderer

[PDF](pat5596693_-_method_for_controlling_a_spryte_rendering_processor.pdf) · [Full summary](pat5596693_-_method_for_controlling_a_spryte_rendering_processor_summary.md)

This patent has software build linked spryte control blocks containing source format, destination geometry, manipulation state, and next-work pointers. A small memory-mapped launch sequence starts a dedicated engine that fetches and executes the list autonomously, batching heterogeneous object-rendering work with little CPU intervention.

### US 5,617,506 — Adaptive Absolute/Delta Value Coding

[PDF](pat5617506_-_method_for_communicating_a_value_over_a_transmission_medium_and_for_decoding_same.pdf) · [Full summary](pat5617506_-_method_for_communicating_a_value_over_a_transmission_medium_and_for_decoding_same_summary.md)

This patent compresses 16-bit audio samples into 8-bit nonlinear codes by testing absolute and previous-sample-delta candidates, locally decoding their rounded variants, and selecting the smallest reconstruction error. The compressed value's low bit identifies the mode, allowing the decoder to distinguish direct and predictive samples without a separate side channel.

### US 5,631,849 — Parallel Image DPCM

[PDF](pat5631849_-_decompressor_and_compressor_for_simultaneously_decompressing_and_compressing_a_plurality_of_pixels_in_a_pixel_array_in_a_digital_image_differental_pulse_code_modulation_system.pdf) · [Full summary](pat5631849_-_decompressor_and_compressor_for_simultaneously_decompressing_and_compressing_a_plurality_of_pixels_in_a_pixel_array_in_a_digital_image_differental_pulse_code_modulation_system_summary.md)

This patent processes multiple diagonally arranged image pixels per cycle so a second-order two-dimensional DPCM predictor can run in parallel without violating neighborhood dependencies. Matching encoder reconstruction keeps prediction state aligned with the decoder while diagonal wavefront sequencing raises compression and decompression throughput.

### US 5,838,389 — Horizontal-Blanking CLUT Updates

[PDF](pat5838389_-_apparatus_and_method_for_updating_a_clut_during_horizontal_blanking.pdf) · [Full summary](pat5838389_-_apparatus_and_method_for_updating_a_clut_during_horizontal_blanking_summary.md)

This patent writes selected ranges of a color lookup table during horizontal blanking so active raster lookup remains visually undisturbed. Address and control circuitry supports targeted or complete updates, while paired table buffers can expand compact pixel codes and provide additional palette or display-mode flexibility.

### US 6,005,561 — Interactive Information Delivery

[PDF](pat6005561_-_interactive_information_delivery_system.pdf) · [Full summary](pat6005561_-_interactive_information_delivery_system_summary.md)

This patent broadcasts encoded media objects— including program-guide and service information—from a head end to an interactive terminal. The terminal decodes and filters objects, combines an icon-based interface with an electronic guide, and uses a smart service navigator to integrate television viewing with selectable information services.

### US 6,009,458 — Persistent Networked Game Objects

[PDF](pat6009458_-_networked_computer_game_system_with_persistent_playing_objects.pdf) · [Full summary](pat6009458_-_networked_computer_game_system_with_persistent_playing_objects_summary.md)

This patent gives a network-retained game object generic attributes that can survive sessions and cross into different titles. Destination-specific mappings translate portable traits into each game's classes and scales—such as converting a fast, lightly armed starship into a quick, weak warrior—while preserving identity and progression independently of presentation.

## PCT Publications

### WO 94/10636 A1 — Player Bus

[PDF](wo09410636a1_-_player_bus_apparatus_and_method.pdf) · [Full summary](wo09410636a1_-_player_bus_apparatus_and_method_summary.md)

This application provides a bidirectional serial bus for daisy-chained entertainment peripherals, distributing device data together with audio and horizontal/vertical display synchronization. An optional infrared segment supports wireless communication while retaining the timing-aware behavior of the logical player bus.

### WO 94/10641 A1 — Audio/Video Computer Architecture

[PDF](wo09410641a1_-_audio_-_video_computer_architecture.pdf) · [Full summary](wo09410641a1_-_audio_-_video_computer_architecture_summary.md)

This application organizes a multimedia computer around prioritized DMA graphics and audio engines sharing memory with a loosely coupled CPU. Compressed imagery remains compact through rendering and is expanded during scanout, while in-band raster controls synchronize display changes and integrated buses connect CD-ROM, controllers, expansion, and external media.

### WO 94/10642 A1 — Controlling a Spryte Renderer

[PDF](wo09410642a1_-_method_for_controlling_a_spryte_rendering_processor.pdf) · [Full summary](wo09410642a1_-_method_for_controlling_a_spryte_rendering_processor_summary.md)

This PCT-family application describes memory-resident linked control blocks that tell a dedicated spryte engine where source images reside, how they are packed and manipulated, and how to map them into destination quadrilaterals. Memory-mapped setup and a command-address write launch autonomous list traversal.

### WO 94/10643 A1 — Improved Image-Data Processing

[PDF](wo09410643a1_-_improved_method_and_apparatus_for_processing_image_data.pdf) · [Full summary](wo09410643a1_-_improved_method_and_apparatus_for_processing_image_data_summary.md)

This application supplies independently controlled red, green, and blue arithmetic paths that can change behavior for each pixel. Selectable sources, shared or per-channel intensity scaling, and cross-signal modulation create shading, highlighting, color filtering, reflections, and blending-like effects in a single real-time stream.

### WO 94/10644 A1 — Improved Spryte Corner and Polygon-Paint Engines

[PDF](wo09410644a1_-_spryte_rendering_system_with_improved_corner_calculating_engine_and_improved_polygon-paint_engine.pdf) · [Full summary](wo09410644a1_-_spryte_rendering_system_with_improved_corner_calculating_engine_and_improved_polygon-paint_engine_summary.md)

This application speeds a quadrilateral image renderer by skipping work whose outcome can be recognized early. A split accumulator avoids needless high-order updates, while a fast “Munkee” unit detects empty or one-pixel spans and bypasses the slower general “Regis” polygon calculation.

### WO 94/10677 A1 — Horizontal-Blanking CLUT Updates

[PDF](wo09410677a1_-_method_and_apparatus_for_updating_a_clut_during_horizontal_blanking.pdf) · [Full summary](wo09410677a1_-_method_and_apparatus_for_updating_a_clut_during_horizontal_blanking_summary.md)

This PCT-family application updates individual entries, ranges, or an entire color lookup table during horizontal blanking, preventing active-video artifacts. Dual table buffers and address manipulation also support compact-pixel expansion and more flexible palette output.

### WO 94/10679 A1 — Multi-Line Video Interpolation

[PDF](wo09410679a1_-_resolution_enhancement_for_video_display_using_multi-line_interpolation.pdf) · [Full summary](wo09410679a1_-_resolution_enhancement_for_video_display_using_multi-line_interpolation_summary.md)

This application stores adjacent low-resolution rows in independently accessible memory banks and derives high-resolution output pixels from distance-weighted neighboring samples. Expansion occurs in the scanout pipeline, improving apparent image resolution without the capacity and bandwidth of a fully expanded stored frame.

### WO 94/10815 A1 — Three-Dimensional Sound

[PDF](wo09410815a1_-_method_for_generating_three-dimensional_sound.pdf) · [Full summary](wo09410815a1_-_method_for_generating_three-dimensional_sound_summary.md)

This PCT-family application turns the segmented path of a moving source into separate ear-specific resampling, filtering, reverberation, and gain. The combined timing, Doppler, head-shadow, distance, and directional-frequency cues create interactive binaural spatial audio from monaural samples.

### WO 94/16382 A1 — Expansion Bus

[PDF](wo09416382a1_-_expansion_bus.pdf) · [Full summary](wo09416382a1_-_expansion_bus_summary.md)

This application enumerates daisy-chained peripherals by broadcasting a start event and pulse train, then propagating an enable transition one device at a time. Each device derives a unique identification code from the pulses counted before the transition arrives, eliminating fixed addresses and separate select wiring.

### WO 94/16383 A1 — Digital Signal Processor Architecture

[PDF](wo09416383a1_-_digital_signal_processor_architecture.pdf) · [Full summary](wo09416383a1_-_digital_signal_processor_architecture_summary.md)

This application describes a cyclic DSP whose timer restarts a short program each sample period, whose two-stage operand buffers smooth pipeline readiness, and whose RAM-mapped FIFOs automate stream input and output. Specialized write-back, branching, register, move, and masking features reduce overhead in repeated real-time signal-processing loops.

### WO 95/02299 A1 — Gamma Correction for a Video Encoder

[PDF](wo09502299a1_-_gamma_correction_for_video_encoder.pdf) · [Full summary](wo09502299a1_-_gamma_correction_for_video_encoder_summary.md)

This PCT-family application normalizes ratio-spaced RGB input segments into one standard interval, corrects them with a shared compact approximation, and scales results back to their original ranges. The map/transform/demap structure replaces a large full-range nonlinear gamma circuit.

### WO 95/12876 A1 — By-the-Line Display-List Management

[PDF](wo09512876a1_-_display_list_management_mechanism_for_real-time_control_of_by-the-line_modifiable_video_display_system.pdf) · [Full summary](wo09512876a1_-_display_list_management_mechanism_for_real-time_control_of_by-the-line_modifiable_video_display_system_summary.md)

This PCT-family application converts application display requests into ordered video line control blocks and coordinates them with actively rendered image buffers. Raster-boundary switching gives the scanout hardware deterministic per-band source and color state without CPU beam racing.

### WO 95/19081 A1 — Multi-Phase Filter / DAC

[PDF](wo09519081a1_-_multi-phase_filter_-_dac.pdf) · [Full summary](wo09519081a1_-_multi-phase_filter_-_dac_summary.md)

This PCT-family application distributes interpolation coefficients among clock phases, computes those phase outputs at the slower input rate, and combines them into a higher-rate digital or analog result. The polyphase organization supports efficient sample-rate increase and reconstruction filtering.

### WO 95/22797 A1 — Amplitude Adaptive Filter

[PDF](wo09522797a1_-_amplitude_adaptive_filter.pdf) · [Full summary](wo09522797a1_-_amplitude_adaptive_filter_summary.md)

This PCT-family application sums a guaranteed-safe base-filter output with a residual correction to obtain a desired response, but drops the residual whenever the prospective sample violates upper or lower limits. It therefore prevents transient ringing while degrading the response only where compliance requires it.

### WO 96/09618 A1 — Real-Time Decompression and Post-Decompress Manipulation

[PDF](wo09609618a1_-_real_time_decompression_and_post-decompress_manipulation.pdf) · [Full summary](wo09609618a1_-_real_time_decompression_and_post-decompress_manipulation_summary.md)

This application adapts decoded full-motion video for an interactive graphics processor through legal-range expansion, programmable horizontal resampling, clipping, and dithering. The converted stream can then undergo real-time geometric transformations and color remapping as a manipulable graphics source.

### WO 96/21202 A1 — Zone Data Streaming

[PDF](wo09621202a1_-_zone_data_streaming_for_3-demensional_video_environment.pdf) · [Full summary](wo09621202a1_-_zone_data_streaming_for_3-demensional_video_environment_summary.md)

This PCT-family application partitions an oversized interactive environment into zones with shared transition subzones. The user's entry into an overlap triggers loading of the likely destination, making the spatial layout itself a prefetch schedule that hides storage latency.

### WO 96/35995 A1 — Snoop Advisory Cells

[PDF](wo09635995a1_-_method_and_apparatus_for_managing_snoop_requests_using_snoop_advisory_cells.pdf) · [Full summary](wo09635995a1_-_method_and_apparatus_for_managing_snoop_requests_using_snoop_advisory_cells_summary.md)

This application maintains an external page-level bitmap indicating where a processor may hold modified cache lines. Other bus-master accesses trigger CPU snoops only for marked pages, and periodic cache synchronization clears the conservative advisory state, reducing needless coherence traffic with a small lookup structure.

### WO 96/36011 A1 — Homogeneous Depth, Occlusion, and Texture Mapping

[PDF](wo09636011a1_-_graphics_system_utilizing_homogeneity_values_for_depth_for_occlusion_mapping_and_texture_mapping.pdf) · [Full summary](wo09636011a1_-_graphics_system_utilizing_homogeneity_values_for_depth_for_occlusion_mapping_and_texture_mapping_summary.md)

This application uses interpolated reciprocal homogeneous depth \(1/w\) both for z-buffer-like occlusion and as the denominator for perspective-correct texture coordinates \(u/w\) and \(v/w\). Block-fixed representation shares scale across related values, increasing effective depth and texture precision with economical storage and arithmetic.

### WO 96/36037 A1 — By-the-Line and By-the-Pixel Video Modification

[PDF](wo09636037a1_-_video_display_system_having_by-the-line_and_by-the-pixel_modification.pdf) · [Full summary](wo09636037a1_-_video_display_system_having_by-the-line_and_by-the-pixel_modification_summary.md)

This application stores image data together with controls interpreted by scanout hardware at line and pixel granularity. Broad line state and fine local selectors can change source addressing, color interpretation, lookup, or combination at exact raster positions without timing-dependent CPU writes.

### WO 96/36178 A1 — Multiple-Sequence MPEG Decoder

[PDF](wo09636178a1_-_multiple_sequence_mpeg_decoder_and_process_for_controlling_same.pdf) · [Full summary](wo09636178a1_-_multiple_sequence_mpeg_decoder_and_process_for_controlling_same_summary.md)

This application controls a configurable MPEG pipeline by extracting stream parameters, quantization state, and macroblocks, reconfiguring shared parse and inverse-quantization hardware, and scheduling decoding and motion compensation through common memory. Retained per-sequence state allows the same resources to process multiple encoded sequences.

### WO 96/37860 A1 — Dither and Vertical-Stripe Pattern Correction

[PDF](wo09637860a1_-_method_and_apparatus_for_detecting_and_modifying_dither_-_vertical_stripe_patterns_in_an_image.pdf) · [Full summary](wo09637860a1_-_method_and_apparatus_for_detecting_and_modifying_dither_-_vertical_stripe_patterns_in_an_image_summary.md)

This application detects alternating color patterns in CD+G tiles that would cause NTSC luma/chroma crosstalk. It averages the involved colors and substitutes that value only in detected dither or stripe regions, trading problematic fine chroma detail for cleaner composite-video output.

### WO 97/41932 A2 — Persistent Networked Game Objects

[PDF](wo09741932a2_-_networked_computer_game_system_with_persistent_playing_objects.pdf) · [Full summary](wo09741932a2_-_networked_computer_game_system_with_persistent_playing_objects_summary.md)

This application persists generic playing-object traits on a network and maps them into each destination game's native character, item, or vehicle structures. Relative role and progression can cross sessions and genres while individual titles retain control over translation and balance; this A2 pamphlet was issued before the international search report.

### WO 97/41932 A3 — Persistent Networked Game Objects with Search Report

[PDF](wo09741932a3_-_networked_computer_game_system_with_persistent_playing_objects.pdf) · [Full summary](wo09741932a3_-_networked_computer_game_system_with_persistent_playing_objects_summary.md)

This A3 republication contains the same generic-attribute and cross-game mapping disclosure as WO 97/41932 A2, allowing networked objects to persist and enter unlike games through title-specific translations. Its distinguishing content is the subsequently available international search report, not a different invention.

### WO 97/43716 A1 — Peripheral-Card Security and Configuration

[PDF](wo09743716a1_-_peripheral_card_security_and_configuration_interface.pdf) · [Full summary](wo09743716a1_-_peripheral_card_security_and_configuration_interface_summary.md)

This application reuses one peripheral-card signal for ROM download while reset is asserted and for a generated authentication bitstream during normal operation. The base system can configure cards and continuously check authorization without dedicating separate connector pins to software data and security.

### WO 97/45836 A1 — Copy-Protected Optical Disk

[PDF](wo09745836a1_-_optical_disk_with_copy_protection.pdf) · [Full summary](wo09745836a1_-_optical_disk_with_copy_protection_summary.md)

This application authenticates optical media through physical properties that ordinary logical copying does not reproduce: a track wobble concentrated at a defined channel-clock fraction or a deliberately varying channel clock measured over a stored test segment. Matching recording and reader apparatus create and verify these mastered signatures.
