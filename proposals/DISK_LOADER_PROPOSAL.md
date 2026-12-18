# A ROM-free disk loader for CoCo 3 programs: proposal

*December 2026, Paul Cunningham + Claude*

## Why this exists

coco-octopus (Infinite Octopus for the CoCo 3 128K) has outgrown LOADM. It
wants to load levels, palettes, music and per-level code from disk while it
runs, between levels, with the CoCo ROMs switched off. Today it is one LOADM
binary, and Disk BASIC's LOADM sets two rules the game has had to work around:

- nothing may load into `$C000-$DFFF` (Disk BASIC runs there during LOADM;
  `?IE ERROR`), and
- nothing may load at `$7DFA` or above (LOADM's workspace).

Because of those rules the game packs its start-up tables into a compressed
stream above the code and unpacks them top down at start (octopus #70). A
loader of our own removes both rules and makes multi-file programs ordinary.

The game is the first customer, but nothing below is game-specific. Any CoCo
3 program built with `fc.py` that wants more than one LOADM's worth of
program and data would use the same pieces.

**One thing this cannot do:** a stock CoCo 3 always powers up in ROM, so
something the ROM starts has to come first. The aim is that after one small
first stage, the program never calls or depends on ROM again.

---

## What already exists

| Piece | Where | State |
|---|---|---|
| `decb.fs`: read RS-DOS files from the WD17xx, no ROM calls | `lib/decb.fs` | Works on the CoCo 1/2. About 1.1 KB of code plus 335 bytes of buffers. Read only. |
| `fujinet.fs`: DriveWire through HDB-DOS | `lib/fujinet.fs` | Calls HDB-DOS's DWRead/DWWrite vectors in cart ROM, flipping to ROM mode for each call. |
| `becker.fs`: XRoar's Becker port | `lib/becker.fs` | Plain byte I/O at `$FF41-$FF42`. No ROM. |
| `mkdsk.py`: build a DECB `.dsk` on the Mac | coco-octopus `tools/mkdsk.py` | Writes type-2 binary files into a 35-track image. |
| The all-RAM kernel and `fc.py` relocation | `kernel/`, `tools/fc.py` | coco-octopus runs entirely in RAM with MC3 set and its own FIRQ at `$FEF4`. |

`decb.fs` already does the hard part: the HALT-and-NMI sector transfer, the
FAT and directory walk, retries, and errors as small numbers. Most of this
proposal is about making it fit a CoCo 3 program that owns the whole
machine.

---

## The problems

Each is numbered so it can be filed, accepted or dropped on its own. They are
in rough order of need.

### P1. The CoCo 3 NMI vector (small, needed first)

`decb.fs` steers the end-of-sector NMI by patching the trampoline at `$0109`.
Its header says a CoCo 3 uses `$FEFD` and that this is not handled yet.

**What we found on the running game (XRoar coco3, 2026-12-18).** The CPU's NMI
vector at `$FFFC` holds `$FEFD`. At `$FEFD` are the bytes `16 02 09`, an
`LBRA` to `$0109` that the CoCo 3 ROM put there at power-up. `$0109` holds
`JMP $D8A1`, Disk BASIC's NMI handler, now at an address the game uses for
tables. So `decb.fs` would probably work on a CoCo 3 today, but only because
the ROM's `LBRA` at `$FEFD` happens to survive. A program that writes its own
vectors in the `$FEF0-$FEFF` page could break it, and so could a different
ROM revision.

**Proposed:** on a CoCo 3 (GIME detected, MC3 set), `_dk-nmi-on` saves and
patches `$FEFD` itself (3 bytes: `JMP handler`), and `_dk-nmi-off` restores
it. CoCo 1/2 keeps `$0109`. One binary runs on both, following the plan's
runtime-probe rule.

**Test:** read a file in XRoar `-machine coco3 -cart rsdos` from an all-RAM
program that has overwritten `$0109`. Today that should fail; with the fix it
should pass.

### P2. Load straight into physical banks

`dk-load` writes to logical addresses, so a file can only land in the CPU's
current 64K map. A CoCo 3 program wants to fill banks the CPU has not mapped.
For example, coco-octopus keeps its level in banks `$31-$34` (display) and
`$36 $37 $3C $3D` (pristine), and reaches them through slot windows.

**Proposed:** `dk-load-bank ( bank offset max slot c-addr u -- len err )`.
It maps the given physical bank into the given MMU slot, writes through that
window, and steps to the next bank at each 8K boundary. It puts back what the
slot held. The program chooses the slot because it owns its map. Files bigger
than 64K then load naturally (on 512K machines too).

### P3. Read sectors straight to the destination

`dk-load-open` reads each sector into `dk-buf` and then copies it with
`CMOVE`. For a 32K level that is 128 extra 256-byte copies. `_dk-read` already
takes a destination address, so whole sectors (all but the last) could go
straight into the target. That saves time and lets a load run close to disk
speed, which is what decides how long a level change takes.

**Also measure:** cycles per sector and the real time for a 32K file, in XRoar
and on hardware. Disk interleave matters here. A floppy formatted by DSKINI
has an interleave, an image built by `mkdsk.py` has whatever order XRoar
presents, and whether consecutive sectors fit between the gaps decides
whether 32K takes about one second or several.

### P4. Footprint and placement

About 1.4 KB in total is a lot for a program that has about 1.2 KB free in
its code area. Two changes would help any program:

- Let the program put the 335 bytes of buffers at a fixed address instead of
  `DATA[PY` blocks (for example `dk-buf` set before first use). Fixed RAM is
  what programs on this toolchain already do for big buffers.
- Make the loader something that can sit in a bank of its own: assembled or
  compiled at a fixed window address, mapped in only while loading. That needs
  the module support in P7, or a loader written as one position-independent
  CODE blob.

### P5. A second transport: DriveWire without the ROM

The user's real CoCo 3 path is a FujiNet. According to `fujinet.fs`, the
FujiNet CoCo cartridge provides HDB-DOS, which speaks DriveWire over the
bit-banger serial port. There may be no WD17xx at all on that machine, so
`decb.fs` cannot reach the disk, and `fujinet.fs` needs the cart ROM.

**Proposed:** split `decb.fs` into a file layer (directory, FAT, granules) and
a sector layer behind one vector, `dk-sector`. Then add sector layers for:

1. **WD17xx**, as today.
2. **DriveWire over the Becker port**, for XRoar testing, with a small
   DriveWire server in Python on the Mac.
3. **DriveWire over the bit-banger**, ROM-free, at the CoCo 3's double-speed
   rate. This is the one real hardware needs.

The DriveWire sector read (OP_READEX: opcode, drive, 3-byte LSN, 256 bytes
back, checksum, status) should be written from the DriveWire specification.
Do not copy HDB-DOS's code. Its bit timing is cycle-exact, so interrupts are
off for each transfer, the same as with the WD17xx.

**Open:** check what the FujiNet CoCo cart actually exposes: bit-banger only,
or a faster cart-bus path. And check how a `.dsk` mounted on the FujiNet maps
to DriveWire sector numbers (LSN = track*18 + sector-1 is the usual layout).

### P6. Write one sector in place

A game wants to keep a high-score table. Full file creation (allocating
granules, writing the FAT and the directory) is a bigger job and can wait.
Overwriting a sector of a file that already exists is not.

**Proposed:** `dk-write-sector ( buf trk sec -- err )` on the WD17xx and
DriveWire layers. The file layer adds `dk-sector-of ( n -- trk sec err )`,
the n-th sector of the open file. The game ships a `HISCORE.DAT` of one
sector and rewrites it. The FAT and directory are never touched.

### P7. Modules: separately built code that calls the main program

`fc.py` builds one program against the kernel's map. A loadable module (a
level's code, say) that calls back into the program needs that program's
addresses.

**Proposed, in order of value:**

1. **`--export-inc FILE`**: write an lwasm include file of the program's
   addresses: each CODE word's entry point, each `FVAR_`, and words marked for
   export. Assembly modules built with lwasm can then use the program's
   variables and routines by name. This is the one coco-octopus needs first:
   its level code is planned as plain 6809 assembly behind a jump table, so
   levels do not depend on Forth.
2. **`--export-map FILE` and `--link FILE`**: compile a Forth module at a
   fixed base against a program's exported map, so its threaded code can call
   the program's words. It is loaded by `dk-load` (or `dk-load-bank`) into a
   window and entered through a header. Relocation already exists in
   `fc.py`, so the module only has to be placed at a known address.

Either way, a check is needed: when the program is rebuilt, its addresses
move. The module should carry the program's build id, and the loader should
refuse a module built against a different build.

### P8. Booting without LOADM

LOADM is the last ROM step and the reason for the `$C000-$DFFF` and
`$7DFA` rules. Two ways to start the program instead:

- **Small LOADM first stage.** A stage 1 of a few hundred bytes, loaded low by
  LOADM, which switches to all-RAM, sets up the GIME and MMU, and loads the
  real program files with `decb.fs` to wherever they belong. The ROM runs only
  for this one step.
- **`DOS` boot track.** Disk BASIC 1.1 and later has `DOS`, which reads track
  34 to `$2600` and jumps in if it starts with `OS` (check this against the
  ROM before relying on it). `mkdsk.py` (or a `../coco` equivalent) would
  write that track. The user types `DOS` and nothing else.

The first is simpler and works with FujiNet's usual flow. The second is nicer
for a finished game. Both end in the same place.

### P9. Interrupts and time during a load

A WD17xx transfer runs with IRQ and FIRQ masked and the CPU halted, and a
bit-banger transfer needs them masked for timing. A program with a timer
FIRQ (coco-octopus: frame clock, sound) stops for the duration. `_dk-frames`
times motor spin-up with the kernel's `vsync`, which polls the PIA field-sync
flag at `$FF03`. That should still work on a CoCo 3 with the GIME timer in
use, but check it.

**Proposed:** say this in the library header, and give programs a hook so
they can blank or freeze the screen and silence sound before a load and
restart their FIRQ afterwards.

---

## Suggested order

1. **P1**, the NMI vector, with its XRoar test. Small, and it unblocks
   everything else on a CoCo 3.
2. **P2 and P3**, bank loads and direct sector reads, measured.
3. **P8**, the first-stage boot. After this, programs are free of the LOADM
   rules.
4. **P7.1**, the export include for assembly modules.
5. **P6**, in-place sector writes.
6. **P5**, DriveWire: Becker first (XRoar), then the bit-banger (hardware).
7. **P4** and **P7.2** as space pressure and module needs show up.

## How to test

- XRoar `-machine coco3 -ram 128 -cart rsdos` with a `.dsk` from `mkdsk.py`,
  booted into an all-RAM program that has overwritten `$0109` and the
  `$C000-$DFFF` area, so any hidden ROM dependency fails loudly.
- XRoar `-cart-becker` with a Python DriveWire server for P5.
- A real CoCo 3 with FujiNet last, after the XRoar results.

## Not in scope

- Creating, deleting or growing files on disk.
- OS-9 / NitrOS-9 disk formats.
- Hard drives and SD-card interfaces other than through DriveWire.
