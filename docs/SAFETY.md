# Device safety rules

These rules apply to development and testing until explicitly revised.

## Allowed during initial reconnaissance

- Read source code, documentation, manifests, and license files.
- Inspect USB device descriptors and MIDI endpoint names.
- Observe passive MIDI traffic.
- Save diagnostic captures.
- Test with synthetic fixtures and disposable local data.

## Not allowed without a separately reviewed test plan

- Firmware flashing, downgrade, or recovery.
- Raw Flash or other persistent memory writes.
- Sending undocumented SysEx or guessed vendor commands.
- Bulk erase, factory reset, or destructive project/sample operations.
- Interrupting a firmware or resource transfer.

## Before device-specific tests

1. Confirm the exact model and hardware revision from the physical label.
2. Record firmware version and connection path.
3. Back up user projects, voices, and samples using a verified method.
4. State exactly what the test sends or changes.
5. Define expected response, timeout, and recovery path.
6. Obtain explicit user approval for any state-changing operation.

## Evidence labels

- **Confirmed** — documented by an authoritative source or reproduced in a controlled test.
- **Observed** — captured on a device, but meaning or full behavior is not yet established.
- **Hypothesis** — plausible interpretation awaiting evidence.
- **Unsupported** — unavailable, incompatible, or contradicted by evidence.

Never present an observed message or hypothesis as a supported feature.
