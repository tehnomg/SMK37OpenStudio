# Protocol research

Keep protocol research separate from application code.

For each finding, record:

- exact device model and hardware revision;
- firmware family and version;
- host OS and connection path;
- source (official documentation, source file, or raw capture);
- raw bytes or a reproducible fixture where licensing and privacy permit;
- interpretation and confidence label;
- whether the behavior is read-only, reversible, or state-changing.

Use the evidence labels defined in [SAFETY.md](../SAFETY.md): Confirmed, Observed, Hypothesis, Unsupported.

Do not send undocumented messages to discover what they do. Prefer source inspection and passive captures.
