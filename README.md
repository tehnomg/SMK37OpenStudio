# M-VAVE Studio

**M-VAVE Studio** is an offline-first companion workstation for the M-VAVE SMK-37 family.

The project aims to bring device connection, MIDI inspection, preset and project management, and—where the device protocol is verified—instrument editing and performance tools into one application.

> **Development status:** initial project scaffold. No device-control capability is claimed to work yet.

## Project principles

- **Offline-first:** local files and local databases; no account or cloud service required.
- **Evidence-based support:** distinguish documented, observed, hypothesized, and unsupported behavior.
- **Safe by default:** no firmware flashing, Flash writes, or undocumented SysEx during initial development.
- **Cross-platform direction:** Windows first; Android considered after the connection and MIDI layers are validated.
- **Factory and OPEN are separate targets:** capabilities and protocols must be established independently.

## Initial scope

1. Inspect the USB/MIDI connection without changing device state.
2. Build a MIDI monitor and capture diagnostics.
3. Establish safe, documented message handling.
4. Create a local preset library with import/export where formats are verified.
5. Add device-specific controls only after protocol evidence and reversible tests.

Factory-firmware control is **not** assumed to be available merely because generic USB MIDI works. SMK37 OPEN support will follow the upstream project's documented interfaces and applicable licenses.

## Development milestones

- **M0 — Reconnaissance:** inspect upstream sources, SDK boundaries, licenses, device variants, and available interfaces.
- **M1 — USB/MIDI Inspector:** detect the device, observe MIDI traffic, and save diagnostic captures.
- **M2 — Local Library:** preset metadata, file organization, and verified import/export.
- **M3 — Verified Device Workflows:** add only controls supported by captured or documented protocol evidence.
- **M4 — Android:** evaluate and implement the Android connection path after Windows validation.

See [docs/ROADMAP.md](docs/ROADMAP.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/SAFETY.md](docs/SAFETY.md), and the [reference device profile](docs/DEVICE_PROFILE.md).

## Repository layout

- `docs/` — project decisions, architecture, roadmap, protocol notes, and safety rules.
- `src/shared/` — platform-independent domain logic (planned).
- `src/windows/` — Windows application and device integration (planned).
- `src/android/` — Android application and native MIDI bridge (planned).
- `tests/` — automated tests and protocol fixtures (planned).

The technology stack is intentionally not locked until M0 confirms the native MIDI and SDK constraints.

## Hardware validation

Before device-specific testing, record the exact model and hardware revision from the keyboard's label. Do not infer compatibility from a product-family name or bootloader name alone.

## Upstream

- [M-VAVE SMK37 OPEN](https://github.com/m-vave/smk37_open)
- [M-VAVE SMK37 Workbench](https://open.m-vave.com/smk37-workbench)

Check upstream licenses and SDK terms before reusing or redistributing code or binaries.
