# 3DO Documentation Archive

This repository collects technical material for the 3DO platform: hardware
specifications and service manuals, ARM and toolchain references, the 3DO
Developer's Documentation Set, patent publications with plain-language
summaries, and slide decks from the 1993 and 1994 3DO Developer Symposia.

## Archive index

| Area | Contents |
| --- | --- |
| [Hardware](#hardware) | 27 PDFs covering Opera, ARM60, component datasheets, console manuals, schematics, and service information |
| [Patents](#patents) | 41 patent PDFs, each paired with a technical summary |
| [Presentations](#presentations) | 74 symposium presentations represented by 1,643 individual slide images and 77 animated GIFs |
| [Software](#software) | ARM programming references, compiler manuals, executable and object format specifications, and the complete Portfolio 2.5 / Toolkit 1.5 HTML documentation set |

PDF and Markdown files can be opened directly. Each presentation directory
contains numbered PNG slides and one or more animated GIF versions. The
historical SDK documentation is a linked HTML site; after cloning the
repository, open [Welcome.html](software/sdk/DevDocs/Welcome.html) in a browser
and navigate from there.

## Hardware

### ARM processor

- [ARM60 datasheet — GEC Plessey Semiconductors](hardware/arm/arm60_datasheet_-_gec_plessey_semiconductors.pdf)
- [ARM60 datasheet — VLSI Technology](hardware/arm/arm60_datasheet_-_vlsi_technology.pdf)
- [ARM60 datasheet — Zarlink Semiconductor](hardware/arm/arm60_datasheet_-_zarlink_semiconductor.pdf)
- [ARM opcode reference](hardware/arm/arm_opcode_reference.pdf)

### Component datasheets

- [Hitachi HM514270AJ-7 DRAM](hardware/datasheets/hm514270aj7.pdf)
- [Toshiba TC528267J-70 DRAM](hardware/datasheets/tc528267j-70.pdf)
- [VP536E video encoder](hardware/datasheets/vp536e.pdf)

### Opera architecture

- [Opera hardware addresses — October 20, 1993](hardware/general/opera_-_hardware_addresses_1993-10-20_.pdf)
- [Opera specification — August 18, 1993](hardware/general/opera_-_specification_1993-08-18_.pdf)

### Manuals, schematics, and service information

- [CL450 MPEG video decoder user's manual](hardware/manuals/cl450_mpeg_video_decoder_users_manual.pdf)
- [GoldStar GDO-101M NTSC-US power-supply schematic](hardware/manuals/goldstar_gdo101m_-_ntsc_us_power_supply_schematic_-_6870s-263aa_941012-2.pdf)
- [GoldStar GDO-101M US owner's manual](hardware/manuals/goldstar_gdo101m_-_owners_manual_us.pdf)
- [Panasonic FZ-10 NTSC-J power-supply schematic](hardware/manuals/panasonic_fz-10_-_ntsc_j_power_supply_schematic_-_etxmm002j2b_npx002j2-1b.pdf)
- [Panasonic FZ-10 NTSC-US power-supply schematic](hardware/manuals/panasonic_fz-10_-_ntsc_us_power_supply_schematic_-_etxmm002a2b_npx002a2-1b.pdf)
- [Panasonic FZ-10 US operating manual](hardware/manuals/panasonic_fz-10_-_operating_manual_us.pdf)
- [Panasonic FZ-10 PAL-EU power-supply schematic](hardware/manuals/panasonic_fz-10_-_pal_eu_power_supply_schematic_-_etxmm002e2b_npx002e2-1a.pdf)
- [Panasonic FZ-10 EU service manual](hardware/manuals/panasonic_fz-10_-_service_manual_eu.pdf)
- [Panasonic FZ-1 NTSC-US power-supply schematic](hardware/manuals/panasonic_fz-1_-_ntsc_us_power_supply_schematic.pdf)
- [Panasonic FZ-1 EU operating manual](hardware/manuals/panasonic_fz-1_-_operating_manual_eu.pdf)
- [Panasonic FZ-1 service manual](hardware/manuals/panasonic_fz-1_-_service_manual.pdf)
- [Panasonic FZ-1 CA/EU service manual](hardware/manuals/panasonic_fz-1_-_service_manual_ca_eu.pdf)
- [Panasonic FZ-1 service supplement — CD-ROM drive breakdown](hardware/manuals/panasonic_fz-1_-_service_manual_supplement_-_cd-rom_drive_break_down.pdf)
- [Panasonic FZ-1 service supplement — main logic board](hardware/manuals/panasonic_fz-1_-_service_manual_supplement_-_main_logic_board.pdf)
- [Panasonic FZ-1 service supplement — main logic board and CD-ROM drive](hardware/manuals/panasonic_fz-1_-_service_manual_supplement_-_main_logic_board_and_cd-rom_drive.pdf)
- [Panasonic FZ-1 service supplement — parts change](hardware/manuals/panasonic_fz-1_-_service_manual_supplement_-_parts_change.pdf)
- [Panasonic FZ-1 service supplement — parts changes and schematic corrections](hardware/manuals/panasonic_fz-1_-_service_manual_supplement_-_parts_changes_and_corrections_of_schematic_diagrams.pdf)
- [Panasonic FZ-1 US technical guide](hardware/manuals/panasonic_fz-1_-_technical_guide_us.pdf)

## Patents

The [patent index](patents/README.md) lists all 41 US and PCT publications,
with links to both the original PDF and a plain-language technical summary.
Topics include the player and expansion buses, audio/video hardware, cel
rendering, display control, image and audio processing, MPEG, streaming,
networking, peripheral security, and optical-disc copy protection.

## Software

### 3DO Developer's Documentation Set

The archived HTML documentation identifies itself as the complete Developer's
Documentation Set for Portfolio 2.5 and Toolkit 1.5.

- [Welcome and usage notes](software/sdk/DevDocs/Welcome.html)
- [Documentation-set index](software/sdk/DevDocs/tphp/0PubFrst.html)
- [Portfolio 2.5 index](software/sdk/DevDocs/ppgfldr/00ppg.html)
  - [Supplementary materials](software/sdk/DevDocs/ppgfldr/smmfldr/00smm.html)
  - [Programming the 3DO Portfolio System](software/sdk/DevDocs/ppgfldr/pgsfldr/00pgs.html)
  - [Programming 3DO Music and Audio](software/sdk/DevDocs/ppgfldr/mgsfldr/00mgs1.html)
  - [Programming 3DO Graphics](software/sdk/DevDocs/ppgfldr/ggsfldr/00ggs.html)
- [Toolkit 1.5 index](software/sdk/DevDocs/tktfldr/00tkt.html)
  - Programmer tools: [Debugger guide](software/sdk/DevDocs/tktfldr/dbgfldr/0dbgfirst.html), [DataStreamer guide](software/sdk/DevDocs/tktfldr/dsgfldr/0dsgfrst.html), and [DataStreamer reference](software/sdk/DevDocs/tktfldr/dsrfldr/00dsrfrst.html)
  - ARM tools: [Reference Manual](software/sdk/DevDocs/tktfldr/arrfldr/0arrfrst.html), [Technical Specifications](software/sdk/DevDocs/tktfldr/atsfldr/0atsfrst.html), [User's Guide](software/sdk/DevDocs/tktfldr/augfldr/0augfrst.html), and [Cookbook](software/sdk/DevDocs/tktfldr/acbfldr/0acbfrst.html)
  - Graphics tools: [Introduction to 3DO Graphics](software/sdk/DevDocs/tktfldr/ginfldr/0ginfrst.html), [Custom Plug-Ins and CCMs](software/sdk/DevDocs/tktfldr/plufldr/0plufrst.html), [Animator](software/sdk/DevDocs/tktfldr/anifldr/0anifirst.html), [PostPro](software/sdk/DevDocs/tktfldr/profldr/0profrst.html), [FontWriter](software/sdk/DevDocs/tktfldr/fowfldr/01FOW.html), and [Video Processing](software/sdk/DevDocs/tktfldr/vidfldr/01VID.html)
  - [Tools for Sound Design](software/sdk/DevDocs/tktfldr/sdtfldr/0sdtfrst.html)

### ARM programming

- [Fixed-point arithmetic on the ARM](software/arm/fixed_point_arithmetic_on_the_arm.pdf)
- [Procedure Call Standard for the ARM Architecture](software/arm/procedure_call_standard_for_the_arm_architecture.pdf)
- [Writing Efficient C for ARM](software/arm/writing_efficient_c_for_arm.pdf)

### Compiler and calling convention

- [ARM Procedure Call Standard](software/compiler/APCS.md)
- [ARM Software Development Toolkit 2.50 Reference Guide](software/compiler/arm_sdt_2.50_reference_guide.pdf)
- [ARM Software Development Toolkit 2.50 User Guide](software/compiler/arm_sdt_2.50_user_guide.pdf)

### Executable, object, and debug formats

#### ARM Image Format (AIF)

- [Comprehensive AIF specification](software/file_formats/AIF/AIF_Specification.md)
- [1989 AIF specification](software/file_formats/AIF/AIF-1989.md)
- [1993 AIF specification](software/file_formats/AIF/AIF-1993.md)
- [ARM DUI 0041C reference chapter](software/file_formats/AIF/ARM_DUI0041C_Reference_Guide_-_ARM_Image_Format.md)
- [RISC OS AIF introduction](software/file_formats/AIF/RISC_OS_ARM_AIF_Format.md)
- [ARM Image Format PDF](software/file_formats/AIF/arm_image_format.pdf)
- [AIF C header](software/file_formats/AIF/aif.h)

#### ARM Object Library Format (ALF)

- [Comprehensive ALF specification](software/file_formats/ALF/ALF_Specification.md)
- [1989 ALF specification](software/file_formats/ALF/ALF-1989.md)
- [1993 ALF specification](software/file_formats/ALF/ALF-1993.md)
- [ARM DUI 0041C reference chapter](software/file_formats/ALF/ARM_DUI0041C_Reference_Guide_-_ARM_Object_Library_Format.md)

#### ARM Object Format (AOF)

- [Comprehensive AOF specification](software/file_formats/AOF/AOF_Specification.md)
- [1989 AOF specification](software/file_formats/AOF/AOF-1989.md)
- [2002 AOF specification](software/file_formats/AOF/AOF-2002.md)
- [ARM DUI 0041C reference chapter](software/file_formats/AOF/ARM_DUI0041C_Reference_Guide_-_ARM_Object_Format.md)

#### Other format references

- [ARM Symbolic Debug Table Format](software/file_formats/ASDTF.md)
- [RISC OS Programmer's Reference Manual — Appendix D](<software/file_formats/RISC OS Programmers Reference Manual - Appendix D - Code file formats.md>)
- [RISC OS PRMs code-file formats](software/file_formats/RISC_OS_PRMs_Code_file_formats.md)

## Presentations

The number in the **Slides** column is the count of individual PNG slide
images. Open a presentation directory to choose an individual slide or its
animated GIF.

### 1993 Developer Symposium

#### Advanced

| Presentation | Slides |
| --- | ---: |
| [3D for the Rest of Us](presentations/dev_sym_93/advanced/3d_for_the_rest_of_us/) | 18 |
| [3D Runtime Tools](presentations/dev_sym_93/advanced/3d_runtime_tools/) | 17 |
| [Advanced Audio Folio Programming](presentations/dev_sym_93/advanced/advanced_audio_folio_program/) | 16 |
| [Advanced Music Library Programming](presentations/dev_sym_93/advanced/advanced_music_library_prog/) | 15 |
| [Data Streaming](presentations/dev_sym_93/advanced/data_streaming/) | 17 |
| [Jetstream Presentation](presentations/dev_sym_93/advanced/jetstream_presentation/) | 16 |
| [Multitasking on 3DO](presentations/dev_sym_93/advanced/multitasking_on_3do/) | 28 |
| [Preparing for MPEG](presentations/dev_sym_93/advanced/preparing_for_mpeg/) | 29 |
| [Tools: Coming Attractions](presentations/dev_sym_93/advanced/tools_coming_attractions/) | 27 |
| [Tricks of the Cel Engine](presentations/dev_sym_93/advanced/tricks_of_the_cel_engine/) | 25 |
| [What Is SoundStage?](presentations/dev_sym_93/advanced/what_is_soundstage/) | 13 |

#### Business

| Presentation | Slides |
| --- | ---: |
| [3DO Channel Distribution](presentations/dev_sym_93/business/3do_channel_distribution/) | 21 |
| [3DO International Association](presentations/dev_sym_93/business/3do_intl_assoc/) | 18 |
| [3DO Marketing](presentations/dev_sym_93/business/3do_marketing/) | 28 |
| [The 3DO Opportunity in Japan](presentations/dev_sym_93/business/3do_opportunity_in_japan/) | 10 |
| [3DO Success Stories](presentations/dev_sym_93/business/3do_success_stories/) | 6 |
| [CD Operations and Duplication](presentations/dev_sym_93/business/cd_operations_and_duplication/) | 33 |
| [Worldwide Software Rollout](presentations/dev_sym_93/business/worldwide_sw_rollout/) | 4 |

#### Creative production

| Presentation | Slides |
| --- | ---: |
| [3D Graphics Tools](presentations/dev_sym_93/creative_production/3d_graphics_tools/) | 5 |
| [3DO Director Extractor](presentations/dev_sym_93/creative_production/3do_director_extractor/) | 6 |
| [Creating Sound and Music](presentations/dev_sym_93/creative_production/creating_sound_and_music/) | 26 |
| [Cross-Platform Art Conversion](presentations/dev_sym_93/creative_production/cross_platform_art_conversion/) | 12 |
| [Digital Video Preparation](presentations/dev_sym_93/creative_production/digital_video_preparation/) | 36 |
| [Interactive Title Design](presentations/dev_sym_93/creative_production/interactive_title_design/) | 15 |
| [Introduction to 3DO Art](presentations/dev_sym_93/creative_production/intro_to_3do_art/) | 19 |

#### Getting started

| Presentation | Slides |
| --- | ---: |
| [The 3DO Peripheral Universe](presentations/dev_sym_93/getting_started/3do_peripheral_universe/) | 21 |
| [Cel Engine Basics](presentations/dev_sym_93/getting_started/cel_engine_basics/) | 32 |
| [Cinepak Programming](presentations/dev_sym_93/getting_started/cinepak_programming/) | 16 |
| [Debugging Hints and Tools](presentations/dev_sym_93/getting_started/debugging_hints_and_tools/) | 21 |
| [Final Steps to Production](presentations/dev_sym_93/getting_started/final_steps_to_production/) | 39 |
| [Introduction to Audio Folio Programming](presentations/dev_sym_93/getting_started/intro_to_audio_folio_program/) | 20 |
| [Introduction to the Music Library](presentations/dev_sym_93/getting_started/intro_to_music_library/) | 21 |
| [Porting Titles to 3DO](presentations/dev_sym_93/getting_started/porting_titles_to_3do/) | 8 |

#### Keynote

| Presentation | Slides |
| --- | ---: |
| [3DO Network Update](presentations/dev_sym_93/keynote_address/) | 17 |

### 1994 Developer Symposium

#### Business

| Presentation | Slides |
| --- | ---: |
| [3DO and Interactive Networks, Part 1](presentations/dev_sym_94/business/3do_and_interactive_networks_1/) | 21 |
| [3DO and Interactive Networks, Part 2](presentations/dev_sym_94/business/3do_and_interactive_networks_2/) | 8 |
| [3DO Corporate Events](presentations/dev_sym_94/business/3do_corporate_events/) | 9 |
| [3DO in Canada](presentations/dev_sym_94/business/3do_in_canada/) | 13 |
| [3DO Marketing](presentations/dev_sym_94/business/3do_marketing/) | 156 |
| [3DO Worldwide Opportunities](presentations/dev_sym_94/business/3do_worldwide_opportunities/) | 12 |
| [Making Money on 3DO — Hawkins](presentations/dev_sym_94/business/making_money_on_3do_-_hawkins/) | 6 |
| [Making Money on 3DO Today](presentations/dev_sym_94/business/making_money_on_3do_today/) | 22 |
| [MPEG Marketing Session](presentations/dev_sym_94/business/mpeg_marketing_session/) | 15 |
| [Secrets of the Retail Channel](presentations/dev_sym_94/business/secrets_of_the_retail_channel/) | 6 |

#### Creative production

| Presentation | Slides |
| --- | ---: |
| [3D Graphics Tools](presentations/dev_sym_94/creative_production/3d_graphics_tools/) | 6 |
| [3DO Animation](presentations/dev_sym_94/creative_production/3do_animation/) | 12 |
| [Blue-Screen Video Techniques](presentations/dev_sym_94/creative_production/blue-screen_video_techniques/) | 11 |
| [Cel Art Effects](presentations/dev_sym_94/creative_production/cel_art_effects/) | 15 |
| [Creating 3DO Audio](presentations/dev_sym_94/creative_production/creating_3do_audio/) | 46 |
| [Digital Video Processing](presentations/dev_sym_94/creative_production/digital_video_processing/) | 36 |
| [Graphics Tools: Coming Attractions, Part 1](presentations/dev_sym_94/creative_production/graphics_tools_-_coming_attractions_1/) | 5 |
| [Graphics Tools: Coming Attractions, Part 2](presentations/dev_sym_94/creative_production/graphics_tools_-_coming_attractions_2/) | 9 |
| [MPEG Encoding](presentations/dev_sym_94/creative_production/mpeg_encoding/) | 48 |

#### Technical 1

| Presentation | Slides |
| --- | ---: |
| [3DO Automated Content Engine](presentations/dev_sym_94/technical_1/3do_automated_content_engine/) | 26 |
| [Creating a Title in Four Months](presentations/dev_sym_94/technical_1/creating_a_title_in_4_months/) | 49 |
| [Data Streaming, Part 1](presentations/dev_sym_94/technical_1/data_streaming_part_1/) | 42 |
| [Data Streaming, Part 2](presentations/dev_sym_94/technical_1/data_streaming_part_2/) | 33 |
| [Debugging Techniques](presentations/dev_sym_94/technical_1/debugging_techniques/) | 20 |
| [Director Extractor](presentations/dev_sym_94/technical_1/director_extractor/) | 14 |
| [Director Player](presentations/dev_sym_94/technical_1/director_player/) | 12 |
| [Prepare Your Title for the World](presentations/dev_sym_94/technical_1/prep_your_title_for_the_world/) | 10 |
| [Programming for 3DO Peripherals](presentations/dev_sym_94/technical_1/programming_for_3do_peripherals/) | 35 |
| [Programming OS: Coming Attractions](presentations/dev_sym_94/technical_1/programming_os_-_coming_attractions/) | 24 |

#### Technical 2

| Presentation | Slides |
| --- | ---: |
| [3D in a 3DO Title](presentations/dev_sym_94/technical_2/3d_in_a_3do_title/) | 24 |
| [3D in a 3DO Title — OFI](presentations/dev_sym_94/technical_2/3d_in_a_3do_title_-_ofi/) | 10 |
| [3D in a 3DO Title — P3DO](presentations/dev_sym_94/technical_2/3d_in_a_3do_title_-_p3do/) | 12 |
| [3DO Audio: Beyond Samples](presentations/dev_sym_94/technical_2/3do_audio-beyond_samples/) | 33 |
| [3DO File-System Tricks](presentations/dev_sym_94/technical_2/3do_file_system_tricks/) | 33 |
| [3DO PC Card](presentations/dev_sym_94/technical_2/3do_pc_card/) | 22 |
| [Maximizing Your Title](presentations/dev_sym_94/technical_2/maximizing_your_title/) | 19 |
| [MIDI on 3DO](presentations/dev_sym_94/technical_2/midi_on_3do/) | 50 |
| [NVRAM Etiquette](presentations/dev_sym_94/technical_2/nvram_etiquette/) | 18 |
| [Programming OS: Coming Attractions](presentations/dev_sym_94/technical_2/programming_os_-_coming_attractions/) | 24 |
| [Software FMV](presentations/dev_sym_94/technical_2/software_fmv/) | 22 |

## Searching the archive

Filenames are descriptive and use lowercase words separated by underscores.
For broad discovery, search paths first, then search the Markdown and HTML
contents:

```sh
rg --files | rg -i 'audio|cel|stream'
rg -i 'ControlAudioFolio' software patents
```
