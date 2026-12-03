# Reference device profile

This file records the first physical reference device for development. User-reported facts and independently verified vendor facts are kept separate.

## User-reported reference device

- Product: **M-VAVE SMK-37 Pro**.
- Firmware shown by the keyboard: **V016**.
- Connection used for initial work: **USB-C**.
- M-VAVE MidiSuite is present on the user's Windows system as a portable/copy-and-run application.
- MidiSuite immediately identified the connected model.
- The user has not yet established which useful settings or workflows MidiSuite exposes; do not infer functionality from device identification alone.

## Vendor documentation cross-check

- M-VAVE's official SMK-37 Pro product page lists MidiSuite (new) and MidiSuite V1.3.7 for the Pro, and lists firmware package **SMK-37 PRO Version V016**, dated 2026-08-12.
- The vendor manual describes MidiSuite for configuring MIDI channels and MIDI assignments/parameters for keys, pads, knobs, and faders.
- This supports treating MidiSuite as a configuration utility for controller/MIDI behavior. It does **not** establish that it is a full editor for the keyboard's internal sound engine or factory synth parameters.

## Open questions

- Exact hardware revision, if exposed separately from the product name.
- Exact MidiSuite build/version installed by the user.
- Which settings can be read from the keyboard, which can be written, and whether writes persist across power cycles.
- Whether MidiSuite communicates over standard MIDI messages, vendor SysEx, or a combination.

## Evidence and test discipline

- Model and firmware above are user-reported observations.
- Vendor support and stated MidiSuite scope are documented by M-VAVE's product/download pages and manual.
- No protocol traffic has yet been captured or decoded by this project.
- Do not send guessed SysEx or perform writes merely to explore the interface.
