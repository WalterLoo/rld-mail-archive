# RLD Mail Archive Skill

`rld-mail-archive` is a portable agent skill for downloading, deduplicating, and archiving wind mast `.rld` email attachments by tower prefix. It is designed to keep raw measurement files traceable while keeping mailbox credentials and project identifiers out of shared prompts, scripts, and repositories.

## What This Skill Covers

- Connect to an IMAP mailbox in read-only mode.
- Filter incoming attachments to `.rld` files.
- Archive files by tower or mast prefix.
- Skip duplicate files without overwriting raw evidence.
- Record a manifest for traceability and later QA.
- Summarize completeness by tower.
- Prepare daily or manual refresh workflows without exposing secrets.

## Repository Layout

```text
rld-mail-archive/
|-- SKILL.md
|-- README.md
|-- RELEASE_NOTES.md
|-- skill.json
|-- .gitignore
`-- agents/
    `-- openai.yaml
```

## Agent Compatibility

### Codex / OpenAI Skills

Codex should load the skill from `SKILL.md`. The `agents/openai.yaml` file provides optional UI metadata such as display name, short description, and default prompt.

Install by copying or cloning this folder into a Codex skills directory, for example:

```text
~/.codex/skills/rld-mail-archive/
```

Then invoke it with:

```text
Use $rld-mail-archive to update an RLD archive from an IMAP mailbox.
```

### OpenClaw

For OpenClaw-style skill loaders, point the loader at the repository root and use `SKILL.md` as the instruction entrypoint. If the loader supports package metadata, read `skill.json` first and then load `SKILL.md`.

Recommended loader hints:

- `name`: `rld-mail-archive`
- `entrypoint`: `SKILL.md`
- `format`: Markdown skill with YAML frontmatter
- `capabilities`: email attachment download, RLD archive, manifest QA

### Hermes Agent

For Hermes-style agent libraries, register the folder as a Markdown skill package. Use `skill.json` for discovery metadata and `SKILL.md` for execution instructions. `agents/openai.yaml` is optional and can be ignored if unsupported.

## Required Runtime Context

The skill does not include downloader code or credentials. At execution time, the agent should collect or confirm:

- IMAP host and SSL port
- mailbox username
- mailbox app password or token, supplied through a protected environment variable
- tower prefix list
- output archive path
- search start date

Use these environment variable names when possible:

```text
RLD_MAIL_USER
RLD_MAIL_PASS
```

## Security Model

This repository is safe to publish because it contains no real mailbox, password, app password, tower number, project name, site name, `.rld` data file, or manifest output.

Do not commit:

- `.env` files
- app passwords or authorization codes
- raw `.rld` files
- `rld_by_prefix/`
- `download_manifest.csv`
- customer, site, or project identifiers

The included `.gitignore` blocks the most common accidental leaks.

## Quick Validation

Before publishing changes, check:

```powershell
rg -n "example-secret|real-project-name|download_manifest|\\.rld$" .
```

Also confirm that `SKILL.md` still has valid frontmatter:

```yaml
---
name: rld-mail-archive
description: ...
---
```

## License

No license has been selected yet. Until a license is added, keep usage private or internal unless the repository owner explicitly grants permission.
