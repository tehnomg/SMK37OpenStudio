# Architecture

Status: provisional. No framework or package layout is locked before M0.

## Intended layers

1. **Presentation** — screens, navigation, user feedback.
2. **Domain** — device capabilities, preset metadata, projects, validation rules.
3. **Application services** — workflows such as capture, import/export, and backup.
4. **Platform adapters** — USB MIDI, filesystem, persistence, and OS integration.

Platform-specific code must remain behind narrow interfaces so that shared logic does not depend on Windows or Android APIs.

## Platform direction

- **Windows first:** validate USB MIDI enumeration, input/output, device lifecycle, and packaging.
- **Android later:** likely requires a native Kotlin bridge for USB host/MIDI behavior; feasibility must be tested rather than assumed.
- **Shared logic:** TypeScript is one candidate, not yet a decision.

A possible UI plus Tauri/Rust Windows shell and Kotlin Android bridge remains a hypothesis until the M0 spike validates dependencies, permissions, and deployment.

## Core interfaces to define

- Device discovery and connection lifecycle.
- MIDI input/output transport.
- Capability registry per exact model, firmware family, and protocol version.
- Capture/logging abstraction.
- Local library and backup storage.

## Design constraints

- No cloud dependency.
- Keep protocol parsing separate from transport.
- Preserve raw captures for later analysis.
- Do not silently send messages when opening a screen or connecting a device.
- Surface unsupported or unknown capabilities explicitly.
