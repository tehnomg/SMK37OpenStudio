# Development roadmap

Status: planning. Milestones are gated by evidence and test results, not calendar dates.

## M0 — Reconnaissance

- [ ] Inspect the upstream SMK37 OPEN source tree and build instructions.
- [ ] Map application source, SDK binaries, firmware packages, and license boundaries.
- [ ] Separate Factory firmware behavior from SMK37 OPEN behavior.
- [ ] Confirm the exact keyboard model and hardware revision.
- [ ] Evaluate Windows USB MIDI access and candidate native libraries.
- [ ] Document known interfaces, unknowns, and a test plan.

**Exit condition:** a reviewed technical note identifying what can be implemented safely, what needs hardware observation, and what is out of scope.

## M1 — USB/MIDI Inspector (Windows)

- [ ] Detect MIDI endpoints and show connection state.
- [ ] Display timestamped MIDI input/output events.
- [ ] Save and reopen diagnostic captures.
- [ ] Add explicit user confirmation before any outbound test message.
- [ ] Test disconnect/reconnect and error handling.

**Exit condition:** reliable observation without undocumented device commands or persistent device changes.

## M2 — Local library

- [ ] Define metadata and local storage format.
- [ ] Add search, tags, favorites, and backup/restore.
- [ ] Implement import/export only for formats whose behavior is verified.
- [ ] Add fixture-based tests.

## M3 — Verified device workflows

- [ ] Add device-specific read/write operations only with protocol evidence.
- [ ] Require backups and confirmation for operations that alter device data.
- [ ] Keep Factory and OPEN workflows explicitly separated.

## M4 — Android

- [ ] Validate USB host and MIDI API behavior on target Android versions.
- [ ] Implement a native connection bridge if required.
- [ ] Reuse shared domain logic where practical.

## Non-goals for the initial milestones

- Firmware flashing or recovery.
- Raw Flash access.
- Guessing undocumented SysEx commands.
- Assuming Factory firmware exposes the same controls as SMK37 OPEN.
