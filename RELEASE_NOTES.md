# Release Notes

## 0.1.0 - 2026-07-01

Initial public skill package.

### Added

- `SKILL.md` with the canonical RLD email archive workflow.
- `agents/openai.yaml` for Codex/OpenAI skill UI metadata.
- `skill.json` for generic agent discovery.
- `README.md` with installation, compatibility, runtime, and safety guidance.
- `.gitignore` rules to prevent accidental publication of secrets and raw RLD data.

### Security

- Removed source-note credentials, mailbox details, tower numbers, project names, and site identifiers.
- Replaced operational secrets with placeholders and environment variable names.
- Documented that raw `.rld` files and manifests must not be committed.

### Compatibility

- Codex/OpenAI: load `SKILL.md`; optionally read `agents/openai.yaml`.
- OpenClaw: use `skill.json` for discovery and `SKILL.md` as the runtime entrypoint.
- Hermes Agent: register the folder as a Markdown skill package and load `SKILL.md`.
