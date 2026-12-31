# Opera (3DO) Hardware Bug Register

Consolidated inventory of documented hardware bugs, silicon errata, races, and
required workarounds. Sources, in priority order:

1. [`hardware/general/opera_-_specification_1993-08-18_.pdf`](https://github.com/trapexit/3do-docs/blob/master/hardware/general/opera_-_specification_1993-08-18_.pdf)
   (the "Opera spec", cover dated 18-August-1993, page footers 11/16/93). Main
   bug material:
   sections 3.6.4 (CEL Render Stopping and Starting), 3.7.7.1 (Descriptions of
   Invalid CCoB Bit Settings), 3.8.2.1 (Super Clipping Bugs), 3.11 (Interrupts,
   BADBITS), 3.18 (DMA), 3.19.7.2 (Control Port Splitter Failure Conditions),
   and the "Software Notices" section (pages 117-120), which is the
   engineers' own numbered bug list.
2. [`hardware/general/opera_-_hardware_addresses_1993-10-20_.pdf`](https://github.com/trapexit/3do-docs/blob/master/hardware/general/opera_-_hardware_addresses_1993-10-20_.pdf)
   (register level rules and omissions).
3. [Portfolio OS v3.0 source](https://github.com/trapexit/portfolio_os/tree/v3.0)
   comments (branch `v3.0`, commit `2251d27`), which document bugs as
   actually hit and worked around in shipping software. Section 12 cites
   these as public GitHub blob URLs.

Note: the spec's formal "Known Problems" section (p. 123) is empty: "Yes, this
is empty. That just means we have not updated this section yet." The real list
is the "Software Notices" section plus scattered hazard notes. "OOPS" entries
are the author's own acknowledged design mistakes.

Quotation note: the PDFs are scans with an OCR text layer that confuses glyphs
(e.g. 0/O, D/O, 8/B, Q/O). Quotes below follow the printed page images; `[sic]`
marks a printed typo.

Classification legend (Opera spec audit, section 14):
- **HW BUG**: silicon defect or erratum, or hardware-caused hang, crash,
  lock-up, unpreventable race, or data corruption admitted in the spec.
- **HW LIMIT**: deterministic architectural limit, missing feature, or
  deliberate design choice.
- **SW CONSTRAINT**: programming rule or sequence; the hardware works as
  designed if the rule is followed.
- **OPEN**: unresolved TODO or unknown in the spec.

Headings in sections 1-11 carry the verdict (combined where an entry contains
both). Address-doc entries are noted as `(address doc)`. Section 12 documents
software bugs in the Portfolio OS source, not hardware defects.

---

## 1. CEL engine (MADAM spryte engine)

### 1.1 Super-clipping circuit hangs (3.8.2.1, p. 67) - HW BUG
"The current silicon has several bugs in the supper clipping circuits. They
will cause the system to hang, and therfore [sic], the use of super clipping in the
'bad' circumstances is forbidden."
Forbidden circumstance, item 1: "Do not use super clipping on LR form CELs."
Portfolio's `DrawCels` arms a watchdog against engine lockups (`SetCEWatchDog`,
default 1,000,000 us; see 12.1).

### 1.2 LCE (locked corner engines) freeze (3.7.7.1 note 4, p. 59) - SW CONSTRAINT
"The LCE bit, which locks the corner engines together, will only function
correctly if the length of each of the pair of source lines is equal. If not,
the engine will freeze."

### 1.3 Invalid CCoB bit settings crash the hardware (3.7.7.1, p. 59) - SW CONSTRAINT
"INVALID means that the hardware will CRASH and do bad things." Named cases:
- LINEAR 8 bit selected with D-Mode 'BPP'.
- LINEAR selected with BPP not 8 or 16: "The hardware may ignore 'LINEAR'
  unless BPP is 8 or 16. Maybe Not."
- "The BPP and LINEAR settings in the CCoB MUST match the format of the
  incoming source data. Lots of things will fail if they do not match. Don't
  mess with this one."
- LCE with unequal source line lengths (see 1.2).

### 1.4 Bad CEL data or first CCB crashes the system (3.6.4, p. 50) - SW CONSTRAINT
"THE SYSTEM WILL CRASH AND BURN if the CEL data or the first CCoB address are
faulty." Related: badly set WOFFSET/TLHPCNT make the DMA engine "barf"; SKPX
can cause "a pre-mature expiration of data or the engine might barf" if the CEL
is not carefully constructed (p. 48).

### 1.5 Unpreventable start race (3.6.4, p. 50) - HW BUG
"Writing to SPRSTRT while the 'CEL-ON' flipflop is already on will have no
effect at all. BUT DON'T DO IT. The race condition of CEL just now ending and
you just now writing is not preventable." Also a CELStuff notice: "DO NOT WRITE
a SPRSTRT when you meant SPRCNTU."

### 1.6 One-shot, bus-gated pause handshake (3.6.4, p. 50) - HW LIMIT
- SPRPAUS "can only be done if the CPU already has the bus."
- The SPRPAUS flipflop "is only a one shot thing"; the engine clears it when it
  takes effect at the end of the current CEL.
- Interrupts hold the PAUSE flipflop in a 'set' condition so the engine pauses
  cleanly.
- `SPRSTOP` resets all engine state: "The data pointers are now WRONG. CEL
  processing is dead."

### 1.7 No inter-CEL overlap in hardware (3.6.4, p. 50) - HW LIMIT
"CEL processing is not overlapped in the hardware. One CEL is allowed to
totally complete prior to starting the next CEL in the list. This total
completion includes the processing of trailing transparent pixels and the
outputting of the last data values to memory."

### 1.8 CPU starvation during render (3.6.4, p. 50; patent US 5,596,693) - HW LIMIT
"Once a render process has started, the CPU is effectively asleep. Nothing has
actually been done to the CPU, it just can't get any cycles (POOF)." Root
cause is deliberate arbitration design: the CPU is "intentionally given the
lowest priority in the arbitration for access to the D-bus... conceived to
perform housekeeping functions only" (US 5,596,693). The patent lists a
separate CPU memory bus only as an alternative embodiment.
Consequence: `DrawCels()` blocks; the only CPU windows are interrupt pauses.

### 1.9 Interrupt + engine-stop lock-up (CELStuff notice 5, p. 119) - HW BUG
"There is a lock-up problem with interrupts and stopping the CEL engine.
(TODO)" No fix documented.

### 1.10 Non-deterministic pixel deposit order (CELStuff notice 3, p. 119) - HW LIMIT
"The order in which pixels are deposited into the frame buffer as a result of
a CEL rendering is not pre-determinable. It is also not time-invariant." A
modification process that involves the modified image data as part of the
process is not repeatable; 2-CEL-engine non-dolo CELs that distort until they
fold back on themselves are likewise non-repeatable. "This is all caused by
the many non-related contenders for the data bus."

### 1.11 CFBD as PPMP input default trashes image data (3.7.7.2, p. 60) - SW CONSTRAINT
D-Mode with the CFBD source selected for either PPMP input (and the source
pixel not transparent) forces a regis read/write; if the PPMP does not
actually use CFBD, "Garbage will be passed to the PPMP which will produce a
meaningless data value... the output structure will be wrong. --- SO, NEVER
USE CFBD AS A DEFAULT SETTING FOR THE PPMP INPUTS---"

### 1.12 CPU access to Regis shape/PIP during CEL processing (p. 27) - SW CONSTRAINT
Listed as an ABORT generator: "CPU access to Regis shape registers or PIP
registers while CEL is in process: Obvious."

### 1.13 CEL hardware register writes while engine on (CELStuff notice 1, p. 119) - SW CONSTRAINT
"DO NOT WRITE to the CEL hardware registers unless you know that the engine is
off."

### 1.14 Interloper protocol fragility (3.6.4.1, pp. 50-51) - SW CONSTRAINT
To run a second cel process mid-render: must catch a CEL boundary, save ALL
engine registers, re-write them, then CONTINUE (never START). No hardware help.

### 1.15 PIPPOS/D-Mode bit collision (3.7.7.1 Cautionary Notes note 2, p. 60) - SW CONSTRAINT
"If the PIPPOS bit is set, the probable bit intended for D-Mode is now being
used for V sub position. Please use the D-Mode override setting for CCoB
provided D-Mode bit, unless you are insane. (Note: Many software people are
insane)".

### 1.16 Software-encoded CEL preamble bits are unchecked (pp. 47-48) - SW CONSTRAINT
"The software bits are ignored by the hardware when written... It is required
that the software correctly create these bits, but you poops are on your
honor. The hardware will not check that you did it right."

---

## 2. MADAM bus, ABORT, and CPU interface

### 2.1 Byte writes to hardware (p. 20, p. 118; address doc p. 4) - SW CONSTRAINT
"Byte writes to the hardware is not supported. Most byte writes to hardware
will result in oddness. Please don't do it. Byte reads are OK." The address
doc: "DO NOT USE BYTE WRITES TO THE HARDWARE." A CPU byte write to MADAM or
CLIO is itself an ABORT generator (p. 27).

### 2.2 Word access with non-zero byte address (p. 27) - SW CONSTRAINT
"If any CPU word access is attempted to ANY ADDRESS with the 2 LSB of the
address (A1,A0) at any value other than ZERO, the access is prevented and an
ABORT is issued."

### 2.3 Illegal requests may hang the system (Software Notices, General 1, p. 118) - SW CONSTRAINT
"Illegal requests to the hardware may cause the system to hang. I will not
discover them all before we ship, so try real hard to follow the rules."

### 2.4 ABORT cannot be prevented (Software Notices, ABORT 1, p. 119) - HW BUG + SW CONSTRAINT
"The hardware can not prevent an ABORT from being issued." ABORT generators:
MMU/physical-address violation, Video DMA request during ROM access, ROM write,
CREADY timeout, byte write to MADAM/CLIO, SPORT request during scan convert,
word access with non-zero byte address, CPU access to Regis/PIP during CEL.
Chain of admitted defects:
- "OOPS, can't do that at release from reset. So, all DMA will be disabled at
  reset."
- "OOPS, can't do that for refresh requests. So, refresh requests will not
  ABORT a ROM access."
- "OOPS. DIPIR reset does not stop video accesses." ROM code must survive a
  ROM-vs-DMA collision abort.
- "OOPS, the ROMOVL bit will be cleared prior to the complete transfer of RAM
  based ABORT code to the RAM. Therefore the first RAM thing to do is to copy
  a single word branch into the ABORT vector in RAM."
- "YET ANOTHER ROM ABORT PROBLEM !!" SWAP to ROM space causes a dual-aborted ROM
  cycle which "could cause a video transfer to miss its cycle window. This
  will glitch the screen but probably not actually damage data."
- ABORT timing rule: "we must remove the ABORT signal before the next memory
  access or R14 will be trashed in the CPU." (p. 26)

### 2.5 Fence only covers CPU accesses (Software Notices, fence, p. 118) - HW LIMIT + SW CONSTRAINT
"The fence ONLY applies to CPU accesses. DMA writes with incorrectly set
addresses will trounce on someone else's RAM space."

### 2.6 CPU mode-bit hazards (Software Notices, CPUStuff, p. 118) - SW CONSTRAINT
- Bank-switch registers: "there is something to be careful about in the very
  next instruction. Read the ARM book."
- Write-protected vector range causes data abort; "other illegal combinations
  of mode bits... will cause scrambled software events."

### 2.7 Interrupt latency is bus-dependent (p. 17) - HW LIMIT
Up to 4 us before an interrupt is recognized ("It could take up to 4 us before
an interrupt is recognized by the CPU... Interrupts MUST NOT be allowed to be
so time critical"). If MADAM holds the bus, current activity must end first
(~24 ticks); ROM access delays up to 1.4 us; SlipStream burst capture up to
4 us.

### 2.8 LOCK-swap DMA dead zone (p. 28) - HW LIMIT
The ARM LOCK signal (read-modify-write swap) "will make the swap operation a
DMA - dead zone of 15 ticks."

---

## 3. CLIO / DMA

### 3.1 DMA must never run with invalid address/length (Software Notices, DMA 3, p. 120) - SW CONSTRAINT
"NEVER allow a DMA to be active without its address and length registers in
good condition. NEVER." Example given: CLUT control word sets video enable
before software has set up the DMA registers. "A good thing to do would be to
ALWAYS have valid addresses in the video DMA stacks."

### 3.2 DMA length counters must be zeroed at reset (DMA 4, p. 120) - SW CONSTRAINT
"The CPU MUST set the length counters of ALL DMA (CLIO) registers at release
from reset to ZERO."

### 3.3 DMA channel shutdown order can hang the system (DMA 5, p. 120) - SW CONSTRAINT
"PAY attention to the order of turning off a DMA channel. If you do not, the
system will hang."

### 3.4 Address/length race while DMA enabled (DMA 6, p. 120) - SW CONSTRAINT
"NEVER change the main address or length registers in the DMA stack while that
DMA is enabled. NEVER. The active DMA could perform a transfer inbetween the
time the address is loaded and the time the length is loaded. This will cause
the address and length to be unsynchronized."

### 3.5 Backup register protection was broken (DMA 7, p. 120) - HW BUG
"OOPS, we flubbed the back-up register protection. So, you cant even change
the backup registers in the DMA stack if that DMA is enabled. The failure is
that the new address may get transfered to the main register, and the OLD
length gets transfered with it. Darn"

### 3.6 DMANFW leaves a corrupted value in a CLIO FIFO (Software Notices, DMA 1, p. 120) - HW BUG
"If a DMANFW has occurred but a bad value is already on its way to CLIO, there
may be a corrupted value in a CLIO FIFO. The CPU needs to clean it up."
DMANFW itself: length-register MSB set = underflow, "a serious error
condition" (p. 96); BADBITS records only the first offending channel.

### 3.7 DMA stack storage is only 22 bits (address doc p. 17) - HW LIMIT
"Currently the hardware only has 22 bits of storage per word. The bits are
accessed on data bus bits 23 through 2. The other bits are ignored for writes
and return 0 for reads."

### 3.8 Modulo bits unprotected (address doc p. 13, DMA section) - SW CONSTRAINT
"These modulo bits need to be set correctly. ONLY ONE or NONE bit(s) of a
group of bits can be set. The hardware does not protect against setting more
than 1."

### 3.9 Full data driving required (address doc p. 4) - SW CONSTRAINT
"Whenever the data bus data source is not defined for the full 32 bits, the
undefined bits MUST BE DRIVEN TOO."

### 3.10 No partial FIFO access (Software Notices, General 3, p. 118) - HW LIMIT + SW CONSTRAINT
"There is no mechanism for accessing the partial contents of any of the FIFOs
in the system. If a FIFO has been filled by some process (such as DSPP or
expansion port read) and not emptied by the normal DMA process, the data left
in the FIFO is not accessible. This means that the length of DMA and FIFO size
and data size need to be matched. oops --- now we have a real flush command"

---

## 4. Display: VDL, CLUT, SPORT, frame buffer

### 4.1 VDL crossing a 1 MB VRAM page boundary (Software Notices, VDL 1, p. 118) - SW CONSTRAINT
"VDLs are not allowed to fall across a 1 megabyte physical VRAM page boundary.
If you do that, the wrong data will get loaded into the CLUT and the wrong
words will be used for control information. Don't do it."

### 4.2 VDL length limit (VDL 2, p. 118) - SW CONSTRAINT
"VDLs are a MAXIMUM of 50 words (of any kind) long. If you exceed that, the
screen will glitch... When FrameCapture works, the maximum will drop to 34."

### 4.3 VDL on the last VRAM page: SPORT violation (VDL 4, p. 118) - HW BUG
"The processing of a VDL that resides in the last page of physical VRAM will
cause a SPORT violation when its mid-line reaches into the next and
(non-existent) VRAM page. This will never be fixed in the hardware, so do not
place VDLs in the last page of VRAM."

### 4.4 Zero-length CLUT section does not work (VDL 5, p. 118) - HW BUG
"Zero length CLUT section of a VDL does not work. This may never get fixed.
The software solution is to place 2 words of x'E1000000' (a NULL) in the list
as a minimum."

### 4.5 No NULL GLUT value (p. 84) - HW BUG
"-OOPS- there is no null GLUT value. We will use the 'Bordercolor' load for
now. We must fix this for later. [TODO]" Related: "Null CLUT command" also
listed as an open item needing description (p. 122).

### 4.6 CLUT display control word sticky bits (VDL 3, p. 118) - SW CONSTRAINT
"When writing a CLUT display control word, most of the bits need to remain the
same as the word last written. Except for the single line vertical
interpolation disable. Maybe others also."

### 4.7 Window feature corrupts underlying frame buffer (p. 38) - HW LIMIT
"If the window data is permitted to actually reside in the current frame
buffer, then the data from the underlying application will be damaged when the
window is rendered... then we have a corrupted display." The spec's proposed
solution (not an implemented fix): reserve VRAM, copy the screen-wide slice
of the frame buffer, and repoint the VOL at that copy.

### 4.8 SPORT protection flipflop not cleared on SC disable (ABORT 3, p. 119) - HW BUG
"The protection flip flop for Sport transfer during video SC is not cleared by
the video or CLUT SC disable process. To really fix it, we would actually need
2 FFs." Race: FF set for a scan convert, software disables video/CLUT SC
before it runs, FF stays set, next SPORT event triggers a spurious ABORT. Same
for a mid-line request from the last display line that is never used.
Workaround: only disable video SC early in Vblank, with a documented
forced-CLUT wait sequence.

### 4.9 Write/fetch collision glitching (p. 41) - HW LIMIT
Writes to the frame buffer being fetched "is probably acceptable, as long as
there is no large scale glitching when writes and fetches collide."

### 4.10 Frame buffer seam and forced fetch (p. 42) - HW LIMIT
"Since the hardware uses the clocking of the VRAM to indicate the timing of
the frame buffer pixels to all of the devices on the video bus, the frame
buffer must be fetched even if none of it is intended to be displayed. [TODO]"
With vertical interpolation disabled and 60 Hz pointer switching, "we could
have an interlaced display."

---

## 5. AMY / GLUT / video encoding

### 5.1 AMY control words need dead space (Software Notices, AMYStuff, p. 118) - SW CONSTRAINT
"AMY codes require dead space between them to operate correctly. Read the
notes." Spec detail (p. 84): "AMY requires 2 pixel times of dead space
(4 V25M cycles = 4 GLUT words) between successive AMY control words... The
minimum requirement due to CLIO logic is (A)(N)(N)(N)(A)(N)..."

### 5.2 DAC glitch filtering (p. 39) - HW LIMIT
An analog low pass filter is required in the output hardware "to clean up the
DAC glitches and to compensate for SINX/X distortion."

### 5.3 GenLock violates NTSC (p. 37) - HW LIMIT
"During GENLOCK operation the phase of burst and the time of H sync are no
longer related to each other. This is in violation of the NTSC specification
but is required for proper locking to non NTSC specification devices."

---

## 6. Video sync / timing

### 6.1 Sync-loss self-recovery loses time (p. 29) - HW LIMIT + HW BUG
H/V counters only accept restart in a window; otherwise they self-restart at
max count. "The real time loss during a V wait will not be corrected for by
other timers. The software must be able to handle it. Also notice that there
is no defined output value to AMY when no video data is fetched due to V wait.
OOPS"

### 6.2 Clock frequency sensitivity (p. 29) - HW LIMIT
"We will allow for a maximum variation from the nominal frequency of +/- 7 %.
If the frequency becomes too high, the digital logic will fail to perform
correctly. If the frequency becomes to [sic] low, we will attempt to maintain
RAM refresh but other functions may fail." Basic clock accuracy only ~50 PPM.

### 6.3 Reset-time MCLK behavior (p. 111) - OPEN
"MCLK is running a 2 tick cycle... The CPU output strobes (MREQ, SEQ) are
ignored until the correct [TODO] number of ticks after reset is released."

---

## 7. DSPP / audio

### 7.1 DSPP register write latency (Software Notices, DSPPstuff, p. 119) - HW LIMIT
"When writing to a register in the DSPP stacks, the write will happen within a
few ticks of the CPU operation, but the value deposited will not be used until
the next time the DSPP program cares to. This could be up to a full DSPP cycle
later (22.6 us). There is a semaphore word that the CPU and the DSPP share to
be used for such situations."

### 7.2 DSPP FIFO underflow/overflow (BADBITS, p. 72) - HW LIMIT
Classified as "not so bad bits": they "could indicate a serious problem" but
may occur occasionally "without real damage." The "really bad bits" are PRIV
and DMANFW, which are "usually fatal to the individual DMA channel or memory
access involved."

### 7.3 Audio interpolation limits (p. 75) - HW LIMIT
Linear interpolation is limited by word size and FIFO depth; sample rate lower
limit ~4.41 KHz (1/10 of 44.1 KHz).

---

## 8. Timers

### 8.1 Timer stack holds only 8 of up to 16 timers (p. 72) - HW LIMIT
"We only have 8 timers, but the software punks will surely want more... So, we
will allow for up to 16 timers but only put 8 of them in the stack for now.
The timers will be numbered 0 -> 15, and if only 8 of them exist, they will be
the odd numbered timers."

### 8.2 Underflow semantics (p. 73) - HW LIMIT
"Once a counter underflows but is not enabled for reload, its resting value is
-1. At underflow, if the reload enable bit is off, the decrement enable bit
will get cleared." A loaded value of 0 counts as 1; loaded N counts N+1.

---

## 9. Control port / SlowBus / expansion

### 9.1 Control port DMA lies about completion (Software Notices, DMA 2, p. 120) - HW BUG
"If the control port DMA says it is done, it lies. There is still a full word
of 32 bits to be sent to the control port. If the software decides to start up
a new control port transfer while the last 32 bits are in process (4 scan
lines), they will be trashed. No big deal, just don't do it."

### 9.2 Control port DMA not double buffered (p. 97) - HW LIMIT
"The DMA hardware for the 32 bit shifters is not double buffered. This means
that the DMA response to a transfer request must be completed prior to the
next control port clock. This limits the minimum period of the clock to the
DMA worst case latency. This latency is currently about 4 us."

### 9.3 Splitter chain failure conditions (3.19.7.2, pp. 100-101) - SW CONSTRAINT
1. More than 1 unconfigured splitter: "the splitters are incorrectly hooked up
   to the system. This is an illegal situation, and the user needs to be
   spanked."
2. Non-overlap requirements can make total clocks exceed the maximum even
   under the bit limit.
3. Deconfiguring an upstream splitter while a downstream one remains
   configured leaves the downstream configuration incorrect and the splitter
   invisible; software must deconfigure downstream splitters found after an
   upstream reconfiguration.

### 9.4 SlowBus has no timeout and unstable addresses (Software Notices, SlowBus 1-2, p. 120) - SW CONSTRAINT
"The SlowBus hardware does not time out subsequent cycle accesses. If a
particular device on the SlowBus has a requirement for dead time between
operations, it is up to the driver code to determine the dead time in real
time and handle the situation correctly."
"The SlowBus does not hold the address stable for the entire cycle. We are
forced to set Bit 15 in MADAM's SLTIME register to force 1 extra tick of hold
time."

### 9.5 SlowBus address lines are early (p. 30) - HW LIMIT
"If the CPU address lines are used, please remember that they are 1/2 cycle
early and some care must be taken to avoid address glitches. For the SAAM on
the SlowBus, we do not have address capture hardware, so we set the bit in the
SlackTime register to force 1 tick of hold time."

### 9.6 Player bus ESD / hot-plug policy (p. 15) - HW LIMIT
Attach/remove must cause "absolutely no permanent damage"; an ESD glitch is
tolerated and "The system may require a reset to recover from the ESD caused
glitch." The liberal policy "does not apply to the expansion bus. Caveat
Explositor." Short circuits "may never cause any permanent damage" is the
requirement, with power-pin protection acknowledged as "the most difficult."

---

## 10. Address decoding / general silicon

### 10.1 16 MB addressing limit (p. 20) - HW LIMIT
"The current revision of the silicon can only address 16 Megabytes of physical
memory."

### 10.2 Physical address violations abort (p. 27) - SW CONSTRAINT
First-silicon ABORT generators include: CPU access outside the 26 bit range,
access above VRAMSIZE or outside DRAMSIZE within RAM range, access to a
non-existent hardware range.

### 10.3 PRIVINT capture register holds only the first violation (pp. 27-28) - HW LIMIT
The violation register "can only be written to once by the PRIVINT hardware
(until it has been cleared)... This will cause the register to capture the
first bad event in a possible series of bad events."

### 10.4 Register map omissions (address doc) - SW CONSTRAINT + HW LIMIT
- An address documented as writable is annotated "Actually, this never made it
  in, so ignore it."
- "THESE ADDRESSES WILL SURELY CHANGE MANY TIMES. DO NOT HARD CODE ANYTHING !!!"
- Reserved addresses x'0 (read-only ID) and x'4 (write-only system info) per
  IC; writes to the ID address are tolerated.

---

## 11. Open items never resolved in the spec (pp. 121-123) - OPEN

- "Known Problems": empty ("we have not updated this section yet").
- "Items That Need Additional Description": the interaction between T-blt,
  D-Bit, Discovered transparent, A-Mode, NoBlack, Background, PIN=0, IPN=0
  ("What affects what?"); "How to end a CEL. There are many ways."; the PPMP
  math; "The LCE, LRFORM bit restrictions."; PIPPOS/BLUELSB choices.
- TODO list includes: "Look at Skip Pix operation, make warnings for bad
  use"; "Is the transparent pix from the unpacker seen by, and used by the
  IPS ??"; "Null CLUT command"; "Must SC be on all the time?"; "dma
  termination (hard rules, page 92)"; CREADY ABORT pre-warning timeout
  ("????? ticks", p. 109).
- Super-clipping bugs section enumerates only one forbidden case ("Do not use
  super clipping on LR form CELs") despite saying "several bugs."
- The CEL interrupt/stop lock-up (1.9 above) is left as "(TODO)".

---

## 12. Bugs confirmed and worked around in Portfolio OS source
(Source: [trapexit/portfolio_os](https://github.com/trapexit/portfolio_os),
branch `v3.0`. Paths are relative to the repo root; blob URLs below pin the
public commit.)

### 12.1 CEL engine: "several serious bugs"
([intgraf.c#L808-L813](https://github.com/trapexit/portfolio_os/blob/v3.0/src/folios/graphics/intgraf.c#L808-L813))
"The cel engine hardware has several serious bugs in it. Do not attempt mess
with the DrawCels routine." The routine encodes the safe handshake:
cel semaphore (`gf_CelSemaphore`), a cascaded pair of hardware timers
(`CREATETIMER_TAG_NUM` = 2) for the `bm_WatchDogCtr` watchdog (default 1 s),
SPRSTRT cold start, `while (*STATBits & SPRON)` interrupt-pause polling
loop, `SuperSwitch()` only inside the SPRPAU
window with the timer stopped, `GRAFERR_CELTIMEOUT` + `SPRSTOP` on watchdog
underflow. Timer read goes directly through
`((HardTimer*)Timer0)[tid].ht_cnt` (the `tm_Read` API call is commented out),
bypassing the normal timer read path.

### 12.2 C-Cube CL450 MPEG decoder hang
([CL450.c](https://github.com/trapexit/portfolio_os/blob/v3.0/src/drivers/devices/fmv/CL450.c))
"the CL450 occasionally hangs if flushed before any data has been sent.
We'll work around this (until C-Cube fixes it) by not flushing unless we have
sent a couple of new packet commands" (`dontFlush` counter, set at :624,
checked at :788 and :806). Also: "fixed a race condition during CL450
initialization" and "Added check for CL450 acceptance of NewPacket command to
avoid race condition."

### 12.3 C-Cube AV110 (Woody) broken SBOF
([AV110.c#L199-L200](https://github.com/trapexit/portfolio_os/blob/v3.0/src/drivers/devices/fmv/AV110.c#L199-L200))
"DO NOT CHANGE THE ORDER OF REGISTER WRITES AND DO NOT USE THE SBOF FEATURE IN
WOODY AS IT IS BROKEN." Also: pcm_div changed 6 to 7 "based on inputs from
Bill... current 2.3 silicon"; TCR = 7 "changed value due to 60kHz limitation
on 2.3 silicon"; "Changed intialization code to work around a Woody reset
bug."

### 12.4 Event Broker off-by-one and device table bug
([eventbroker/](https://github.com/trapexit/portfolio_os/tree/v3.0/src/apps/eventbroker))
EventBroker.c:18 "The same bug that Dave fixed for me about a month ago -- an
off-by-one"; EventBroker.c:113 "Devices 0x58-0x7F do not work right, due to
accessing the wrong table"; DefaultDriver.c:22 protection against "(buggy,
crash-prone) versions of the Event Broker".

### 12.5 DIPIR digest hang
([appdigest.c#L420-L423](https://github.com/trapexit/portfolio_os/blob/v3.0/src/kernel/dipir/appdigest.c#L420-L423))
"NOTE: if we cannot find 15 blocks to digest, the title will appear to just
hang... so a certain minimum size is required."

### 12.6 DeleteDevice does not work
([devices.c#L222](https://github.com/trapexit/portfolio_os/blob/v3.0/src/kernel/sherry/devices.c#L222))
"CAVEATS: This function does not work. What more can I say?"

### 12.7 CD-ROM DIPIR stack kludge and header corruption
([cdromdipir.c](https://github.com/trapexit/portfolio_os/blob/v3.0/src/kernel/dipir/cdromdipir.c))
"reserveStack = FALSE; // KLUDGE" (:259); "Note that we corrupt two words
before osaddr, but that's ok (its the loadaddr+size header)" (:985).

### 12.8 EEPROM verify never tested
([eeprom.c#L194](https://github.com/trapexit/portfolio_os/blob/v3.0/src/apps/eeprom/eeprom.c#L194))
"As of 1/14/94, Dale Luck says this verify code was never tested AND DOES NOT
WORK!!!"

---

## 13. Cross-reference: why CPU/CEL parallelism is impossible - HW LIMIT (deliberate design)

Not a bug but a deliberate arbitration design, documented consistently:
- Opera spec 3.6.4: CPU "effectively asleep... can't get any cycles (POOF)";
  "If the CEL engine is on but not paused, the CPU should just sit in its
  status bit check loop. This is a temporary situation and will soon change."
- US 5,596,693 / WO 94/10642: CPU has lowest D-bus arbitration priority;
  spryte engine "retains exclusive control of the D-bus until either it
  finishes processing all the SCoBs in the list, or an interrupt occurs";
  separate CPU memory bus listed only as an alternative embodiment.
- WO 94/10641 (AV computer architecture): graphics engines have "a
  significantly higher bus priority than does the CPU."
- SDK FAQ (6gpgb.html, "CPU and DMA"): "When the cel engine is running, the
  CPU can't operate. When the cel engine finishes, the CPU can operate
  again... The cel engine pauses for CPU interrupts."
- Portfolio intgraf.c: the only CPU windows during a render are the
  SPRPAU/interrupt pauses the polling loop already exploits.

---

## 14. Opera spec audit: verdict classification

Scope: Opera Hardware Specification (1993-08-18) only. Address-doc entries
(sections 3.7-3.9, 10.4) and Portfolio OS source bugs (section 12) are outside
this audit. Verdicts are defined in the legend at the top; the section 1-11
headings carry them. The tables below classify every spec bug/hazard claim,
including claims not previously listed in this register.

### 14.1 Real hardware bugs / errata (HW BUG)

| Ref | Claim | Evidence |
|---|---|---|
| 3.8.2.1 p.67 | Super-clipping bugs hang the system | "several bugs in the supper clipping circuits. They will cause the system to hang"; LR-form super clipping forbidden |
| 3.6.4 p.50 | SPRSTRT write while CEL-ON races the engine ending | "The race condition of CEL just now ending and you just now writing is not preventable" |
| CELStuff 5 p.119 | Interrupt + CEL-engine stop lock-up | "There is a lock-up problem with interrupts and stopping the CEL engine. (TODO)" |
| ABORT 3 p.119 | SPORT protection FF not cleared by SC disable | Causes spurious ABORT; "To really fix it, we would actually need 2 FFs" |
| ABORT 1 p.119 | DIPIR reset does not stop video accesses | "OOPS. DIPIR reset does not stop video accesses" -> ABORT during ROM code |
| ABORT 1 p.119 | ROMOVL clears before RAM ABORT code transfer completes | "OOPS, the ROMOVL bit will be cleared prior to the complete transfer..." |
| ABORT 2 p.119 | SWAP to ROM space -> dual-aborted ROM cycle | "YET ANOTHER ROM ABORT PROBLEM !!"; video may miss its window -> screen glitch |
| DMA 7 p.120 | Backup register protection broken | "OOPS, we flubbed the back-up register protection"; new address gets old length |
| DMA 2 p.120 | Control-port DMA falsely reports done | "If the control port DMA says it is done, it lies"; last 32 bits still shifting |
| DMA 1 p.120 | DMANFW can leave corrupted value in CLIO FIFO | "there may be a corrupted value in a CLIO FIFO. The CPU needs to clean it up" |
| VDL 4 p.118 | VDL in last physical VRAM page causes SPORT violation | "This will never be fixed in the hardware" |
| VDL 5 p.118 | Zero-length CLUT section of a VDL does not work | "This may never get fixed" |
| 3.15.7 p.84 | No NULL GLUT value | "-OOPS- there is no null GLUT value"; Bordercolor workaround |
| 2.5 p.29 | No defined AMY output on V wait | "no defined output value to AMY when no video data is fetched due to V wait. OOPS" |
| spec 6.1.2 p.113 | PON leaves MSYS/MCTL illegal | "They were set to an illegal value by PON" |
| spec 6.2 p.115 | Haphazard CLUT/video DMA enables lock up silicon | "the silicon can lock up, requiring a hard reset to regain functionality" |
| spec 6.2 p.115 | Memory config change with running video/CLUT DMA fails/locks up | "probably fail and possibly lock up the hardware" |

Notes: spec 3.15.9 p.89 says NULLCLUT "prototypes may still write to the CLUT,
but the real silicon will not" (prototype-only defect, fixed in production).
Spec 3.8.2 p.67 says source-line termination "did not work; we don't have
source line termination" (dropped feature, not a live erratum).

### 14.2 Hardware limits / architectural constraints (HW LIMIT)

| Ref | Limit |
|---|---|
| 3.6.4 p.50 | CPU gets no bus cycles while the CEL engine runs except interrupt/pause/done windows; no inter-CEL overlap; SPRPAUS one-shot and requires the CPU already hold the bus |
| 3.18 p.92 | CPU has lowest OMA bus priority; runs only when no other requester wants the bus |
| CELStuff 3 p.119 | CEL pixel deposit order is not pre-determinable and not time-invariant (bus arbitration nondeterminism) |
| 3.6.3.1 p.48 | VCNT = -1 fetches a huge CEL; no zero-line-count value |
| 2.3.1 p.20 | Current silicon addresses only 16 MB physical memory |
| 2.3.1 p.21; 2.3.6 p.25 | OMA cannot access ROM/SlowBus; SlowBus is 8-bit and byte-oriented; expansion/SlowBus/CPU RAM have CEL/display/CLUT restrictions |
| 2.2.2 p.16-17 | ARM package timing prevents 25 MHz single-internal-cycle operation |
| 2.2.3 p.17 | Interrupt latency up to ~4 us (bus-dependent) |
| 2.4.2 p.27 | PRIVINT capture register stores only the first violation |
| 2.4.3 p.28 | MMU translator not implemented in first silicon; fence covers only nonprivileged CPU writes (not reads or DMA) |
| 2.4.4 p.28 | ARM LOCK swap creates a DMA dead zone of 15 ticks |
| 2.5 p.29 | Sync-loss H/V counters self-restart; V-wait time loss is not corrected; clock tolerance +/-7%, ~50 PPM |
| 2.8 p.30 | SlowBus CPU address lines are 1/2 cycle early; SAAM has no address capture (hold-time bit required) |
| 2.3.4 p.24; 3.2 p.34 | Display lines and VRAM-SPORT mid-line transfers cannot cross a physical VRAM page boundary |
| 3.1.1 p.33 | A VRAM special mode persists until reset; software must issue CBRFR at init |
| 3.2.5 p.37 | GenLock violates NTSC timing, by design |
| 3.2.9 p.38 | Window data in the current frame buffer damages underlying display data; spec proposes VRAM-copy workaround |
| 3.3.1 p.39 | Luminance bandwidth reaches 6.136 MHz; analog LP filter needed for DAC glitches/SINX/X |
| 3.5.3 p.40, 42 | Frame buffer must be fetched even when undisplayed; write/fetch collisions may show partial images or glitches (accepted) |
| 3.5.4 p.42 | No double-height 480 mode; software must scale |
| 3.8.2 p.67; 3.9.1.2 p.68; 3.10 p.69 | No source line termination, no line draw, no hardware collision detection |
| 3.15.4 p.79-80 | Interlaced transparency has no second-field real-time data; "may be bad. We have no choice." |
| 3.15.5 p.81 | Color palette max ~50 words; cannot cross a 1 MB boundary |
| 3.15.8 p.85 | Horizontal interpolators off at first/last pixel; software has no way to supply valid values |
| 3.16.1 p.90; 3.16.3 p.91; 3.17 p.91 | No long divide, floating point, square root, list OMA, or true coprocessor in silicon |
| 3.18 p.93-94 | CLIO OMA requests not double buffered (14 ticks); length-MSB underflow detection caps transfers at 8 MB |
| 3.19 p.97; 3.19.2 p.98 | Control-port shifter DMA not double buffered (~4 us minimum clock); max useful bit count 1888; padding and minimum 2 words |
| 3.19.7.2 p.101 | Splitter chain non-overlap/cascade limits and deconfiguration hazard |
| 3.12 p.72 | Timer stack holds only 8 of up to 16 timers; local timers may disappear |
| 3.13.3 p.75; 3.13.6 p.76; 3.13.8 p.76 | Audio interpolation range limits; single DAC set makes master volume affect line out; mixing eight 16-bit sounds loses the bottom 3 bits at the 16-bit DACs |
| 3.20 p.102 | Video display activity cannot refresh RAM; burst refresh is required |
| spec 6.3 p.115 | Watchdog cannot be disabled from software; RC timing limits |
| spec 6.5 p.116 | No general-purpose serial ports on prototypes |
| 2.1.1 p.15; 2.2.6 p.18 | ESD/short-circuit tolerance and bus-float/leakage requirements |

### 14.3 Software constraints (SW CONSTRAINT)

These are rules/sequences the software must follow. The hardware works as
designed; violating a rule can hang or corrupt, but the spec does not describe
a silicon defect.

**CPU, bus, reset, ABORT**
- Byte writes to hardware are unsupported and cause oddness (2.3.1 p.20;
  Software Notices General 2 p.118).
- Word accesses must be aligned; non-zero A1/A0 causes ABORT (p.19; ABORT
  generator list p.27).
- "Illegal requests to the hardware may cause the system to hang"; follow all
  rules (General 1 p.118).
- Establish ABORT vectors before any ABORT-causing event; remove the ABORT
  signal before the next memory access or R14 is trashed (p.26; ABORT 1 p.119).
- Fence covers only nonprivileged CPU writes; it does not cover DMA, so DMA
  addresses must be validated by software (fence p.118; 2.4.3 p.28).
- Bank-switch register next-instruction hazard; invalid mode-bit combinations
  cause scrambled software events (CPUStuff p.118).
- Interrupt handling must tolerate ~4 us latency; FIRQ must not change while
  MCLK is high; level-sensitive interrupt sources must not pulse (2.2.3 p.17;
  3.11 p.69; 3.11.1 p.70).
- PON/reset sequence: wait 100 ms, clear reset status bits, rewrite safe
  MSYS/MCTL (spec 6.1.2 p.112-113); SOFT-RESET code must not execute from CLIO
  space (p.111); never write H/V counters during real operation (p.113);
  tickle the watchdog (spec 6.3 p.115).
- Follow the exact CLUT/video DMA disable/enable sequence (VCOUNT 10-13
  windows) and set memory-control bits after SOFT RESET (spec 6.2 p.115).

**DMA / OMA**
- Never have a DMA active without valid address and length registers (DMA 3
  p.120).
- Set ALL OMA (CLIO) length counters to zero at reset release (DMA 4 p.120).
- Wrong OMA channel shutdown order hangs the system (DMA 5 p.120).
- Never change address/length of an enabled DMA (DMA 6 p.120).
- Follow the fixed DMA termination order: "Do it wrong and you die" (3.18.4
  p.96).
- OMA addresses/lengths of 0 are illegal control flags; negative length is a
  software error (3.18.2 p.94-95).
- Match DMA length to FIFO/data size; use the flush command to empty a partly
  filled FIFO (General 3 p.118).
- Enable video DMA for any video-bus activity, including V-blank SlipStream;
  addresses must be valid (3.15.9 p.89).
- Control-port init: first word is garbage, ignore padding, re-enable each
  field (3.19 p.97); follow the DIPIR clear sequence (3.22.1 p.103-104).

**CEL / PPMP**
- Set BPP/LINEAR consistently; invalid CCoB combinations make the hardware
  "CRASH and do bad things" (3.7.7.1 p.59).
- LCE requires equal source line lengths; otherwise the engine freezes (p.59).
- Bad CEL data or a bad first CCoB address makes the system "CRASH AND BURN"
  (3.6.4 p.50).
- Never write SPRSTRT while CEL-ON; never write CEL registers unless the
  engine is off; do not confuse SPRSTRT with SPRCNTU (3.6.4 p.50; CELStuff
  1-2 p.119).
- Preamble software bits must be created correctly; the hardware does not
  check them (pp.47-48).
- SKPX must be constructed to avoid premature data expiration or the engine
  may "barf" (p.48).
- Never use CFBD as a PPMP default; inappropriate CFBD selection produces
  garbage output (3.7.7.2 p.60; CELStuff 4 p.119).
- PIPPOS conflicts with D-Mode; use the D-Mode override setting (p.60).
- Interloper code must save/restore all registers and CONTINUE (not START)
  (3.6.4.1 pp.50-51).
- Invalid PPMP bit combinations must not be used (3.7.5 p.57).
- Totally literal CEL source must be 16 bpp, even size and even starting line,
  or extra garbage appears (p.64).

**Display / CLUT / SPORT / audio**
- VDLs must not cross 1 MB VRAM page boundaries, must not exceed 50 words (34
  with FrameCapture), and must not live in the last VRAM page (VDL 1-2, 4
  p.118).
- CLUT display control word bits are sticky; preserve them as required (VDL 3
  p.118).
- Zero-length CLUT section needs 2 NULL words (VDL 5 p.118).
- AMY control words require dead space/null control codes (AMYStuff p.118;
  p.84).
- SPORT only during V blank and must not collide with forced CLUT, VIRS, CC,
  or SlipStream captures (3.1.1.1 p.33; 3.2.7 p.38).
- Perform the otherwise-useless SPORT read after write transfers to clear the
  hardware protection bit (3.1.1 p.33).
- Issue CBRFR at VRAM init to clear the persistent VRAM mode (p.33).
- When changing DISPMOD or double-SC rate, set BOTH current and previous
  frame-buffer addresses, else data "will be kaka" (3.15.9 p.89).
- Frame-buffer address low bits and direct-CPU-rendering positional bits must
  be set correctly (3.15.5 p.82; 4.0 p.107).
- Select modulo bits correctly; only one or none per group (3.5.2 p.41).

**SlowBus / splitter / control port**
- SlowBus dead time is the driver's responsibility; set SLTIME bit 15 /
  SlackTime hold bit to compensate for late address hold (SlowBus 1-2 p.120;
  2.8 p.30).
- Follow splitter configuration/deconfiguration rules (3.19.7.1-2 p.100-101).
- More than one unconfigured splitter is an "illegal situation" (p.101).

### 14.4 Open / TODO claims (OPEN)

- "Known Problems" section is empty: "we have not updated this section yet"
  (p.123).
- Cache/interrupt timing problem "to be worked out" (3.11.5 p.72).
- OMA priority description flagged "(WRONG), pause !!! [TODO]" (3.18 p.92).
- GenLock VSYNC restriction (3.19.10 p.102).
- Dither formula "still under test" (3.15.10 p.89).
- Composite blanking operation during V blank needs correct handling
  (3.15.7 p.84).
- CREADY ABORT pre-warning timeout "????? ticks" (5.1 p.109).
- MCLK reset strobe timing "[TODO]" number of ticks (p.111; see 6.3).
- DSPP tick counter expiration "(0 or -1 ??)" (3.13.1 p.74).
- SlipStream decoder description p.37; CC decoder (TODO) p.38.
- Math invocations TODO (3.16.2 p.90); FM sound generation TODO (3.13.7
  p.76); reset-state TODO list (p.111); Open Items/TODO lists (pp.121-122).

### 14.5 Spec claims added to the register by this audit

Sections 1-11 previously contained 14 of the 17 HW BUG rows above (the
super-clipping hang, SPRSTRT race, CEL stop lock-up, SPORT protection FF,
DIPIR/ROMOVL/SWAP ROM-abort defects, backup-register flub, control-port DMA
lie, DMANFW FIFO corruption, VDL last-page and zero-length CLUT defects, NULL
GLUT omission, and AMY V-wait output). The following spec claims were not in
sections 1-11 and are recorded here:

- **HW BUG:** PON illegal MSYS/MCTL (spec 6.1.2 p.113); haphazard CLUT/video
  DMA enable lock-up and memory-config-change lock-up (spec 6.2 p.115).
- **HW LIMIT:** OMA/ROM/SlowBus access restrictions (2.3.1 p.21; 2.3.6 p.25);
  ARM package timing preventing 25 MHz single-internal-cycle operation (2.2.2
  p.16-17); MMU translator absent in first silicon (2.4.3 p.28); display-line
  / VRAM-SPORT page-boundary rule (2.3.4 p.24; 3.2 p.34); VRAM special-mode
  latch/CBRFR requirement (3.1.1 p.33); 6.136 MHz luminance bandwidth (3.3.1
  p.39); no 480 double-height mode (3.5.4 p.42); no source line termination,
  line draw, or collision detection (3.8.2 p.67; 3.9.1.2 p.68; 3.10 p.69);
  missing second-field transparency data (3.15.4 p.79-80); palette max ~50
  words and 1 MB boundary (3.15.5 p.81); edge-pixel interpolators off (3.15.8
  p.85); missing long divide/floating point/sqrt/list OMA/coprocessor (3.16.1
  p.90; 3.16.3 p.91; 3.17 p.91); CLIO OMA 14-tick and 8 MB limits (3.18
  p.93-94); control-port 1888-bit limit (3.19.2 p.98); audio master-volume
  line-out coupling and 8-sound mix LSB loss (3.13.6 p.76; 3.13.8 p.76);
  display cannot refresh RAM (3.20 p.102); watchdog cannot be disabled in
  software (spec 6.3 p.115); no general serial ports on prototypes (spec 6.5
  p.116); bus-float/leakage requirement (2.2.6 p.18).
- **SW CONSTRAINT:** PON/reset sequence and H/V-counter write warning (spec
  6.1.2 p.112-113); CLUT/video DMA enable/disable sequence (spec 6.2 p.115);
  DISPMOD/double-SC-rate address rule (3.15.9 p.89); SPORT V-blank/no-collision
  rule (3.1.1.1 p.33; 3.2.7 p.38); SPORT dummy-read and CBRFR init (3.1.1
  p.33); DIPIR clear sequence (3.22.1 p.103-104).
- **OPEN:** cache/interrupt timing (3.11.5 p.72); OMA priority "(WRONG)...
  [TODO]" (3.18 p.92); GenLock VSYNC restriction (3.19.10 p.102); dither still
  under test (3.15.10 p.89); composite blanking TODO (3.15.7 p.84); DSPP tick
  counter "(0 or -1 ??)" (3.13.1 p.74); SlipStream/CC decoder TODOs (p.37-38);
  math invocations TODO (3.16.2 p.90); FM sound generation TODO (3.13.7 p.76).

Not bugs: CPU starvation during CEL and lowest-priority bus arbitration are
deliberate design choices (HW LIMIT, section 13); byte writes, alignment,
CCoB validity, VDL placement, DMA programming rules, and reset sequences are
software constraints.
