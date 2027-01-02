# motorola-vdg-6847

The Motorola MC6847 video display generator, as a Rust crate you can use on
its own.

| Crate | Registry |
|---|---|
| [`emu198x-motorola-vdg-6847`](https://github.com/emu198x/motorola-vdg-6847/tree/main/crates/emu198x-motorola-vdg-6847) | [crates.io](https://crates.io/crates/emu198x-motorola-vdg-6847) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Acorn Atom and the Dragon 32 use it.

## What it models

The crate turns display memory and the VDG's control lines into pixels:

- **Alphanumeric text:** a 32 by 16 screen of 8 by 12 cells, with inverse
  video, a second colour set, and the semigraphics cells that share the
  alphanumeric memory format.
- **Graphics:** the eight graphics modes selected by GM0 to GM2, in two and
  four colours.
- **Control lines:** A/G, CSS and INT/EXT, with a decoder for the Dragon's PIA
  port B bits.
- **Palette:** a default set of colours, which you can replace.
- **Timing figures:** the NTSC and PAL pixel clocks, the horizontal geometry
  Motorola documents, and the framebuffer sizes the Dragon's PAL overscan frame
  uses.

You can render a whole frame, one line, or one display byte at a time, so a
host can follow the beam. The crate holds no bus: you pass a closure that
reads display memory.

The source describes one MC6847 and does not distinguish chip variants. I have
not checked whether any variant behaves differently.

## Using it

```rust
use emu198x_motorola_vdg_6847::{VdgControl, VdgPalette, render_visible_argb};

let control = VdgControl::from_dragon_pia1_port_b(0x00); // alphanumeric
let frame = render_visible_argb(|_address| 0x20, control, VdgPalette::default());
assert!(!frame.is_empty());
```

The [API documentation](https://docs.rs/emu198x-motorola-vdg-6847) is on
docs.rs.

## How it is checked

The tests are unit tests in
[`src/lib.rs`](https://github.com/emu198x/motorola-vdg-6847/blob/main/crates/emu198x-motorola-vdg-6847/src/lib.rs).
They check text decoding and rendering, semigraphics, the RG6 and CG6
graphics modes, that the line, byte and beam renderers match the whole-frame
renderer, the PAL overscan clock and expansion, and the horizontal geometry
constants. Reference sources come from comments in the source, not from the
tests.

| Area | Checked against |
|---|---|
| Horizontal geometry | Figures the source attributes to Motorola: 193.1 clock periods blanking to blanking, and 28.3 to the start of the active display |
| Character font | Derived from XRoar's generated `font-6847.c` reference data |
| Default colours | XRoar's default "ideal" VDG voltage palette, through PAL display conversion |
| Pixel clocks | The source says they follow from the chip's documented figures |
| PAL overscan frame size | A pixel clock against a 52.0 microsecond active line, in a test |

XRoar is an emulator, not a measurement of hardware. No test here compares the
crate with a recording from a real Dragon or Atom.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Amotorola-vdg-6847),
where this chip's issues carry the `chip:motorola-vdg-6847` label. This list was
last checked against it on 10 December 2026.

- **Rendering is per byte.** Mid-byte effects inside a character cell and
  exact horizontal-blank geometry are not modelled. The issue was filed
  for the Acorn Atom.
  ([emu198x#2536](https://github.com/emu198x/emu198x/issues/2536))

## Uncertainties

These are places where I don't know that the crate is right.

- **The visible crop.** The text framebuffer is 372 pixels wide. The Dragon's
  display calibration uses a 372 by 243 crop, and nobody has yet checked it
  against full PAL overscan or the 386 half-pixel span the source derives
  from Motorola's figures.
  ([emu198x#2544](https://github.com/emu198x/emu198x/issues/2544))

## Not modelled

- **Artifact colours in RG6.** The crate draws the densest two-colour graphics
  mode as plain foreground and background, which is what the chip puts out. The
  red and blue that American CoCo games count on are made later, by an NTSC
  television decoding the dots, so they belong to the machine's video signal
  and the display. Motorola's data sheet (1984) says the chip suppresses the
  colour burst in this mode, and the waveforms in its *Microprocessors Data
  Manual* (1981) limit that to CSS high. The crate has no output for the burst;
  a machine can work it out from the control pins.
  ([emu198x#158](https://github.com/emu198x/emu198x/issues/158))
- **The full blanking-to-blanking span in the framebuffer.** The source says
  the framebuffer is a runtime-visible crop, not that span. The crate keeps
  the Motorola-derived constants separate, and a test asserts that the crop
  and the constants differ.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine, the video mode and the control line values, include the program or register
sequence, and say what real hardware does and how you know: a data sheet page, a recording, or a photograph of the screen.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/motorola-vdg-6847/blob/main/crates/emu198x-motorola-vdg-6847/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
