---
name: rld-mail-archive
description: Download, deduplicate, and archive wind mast `.rld` email attachments by mast/tower prefix with a manifest and repeatable QA checks. Use when Codex needs to collect RLD raw measurement files from an IMAP mailbox, organize them by tower number, update an existing RLD archive incrementally, create or review a download script, schedule a daily RLD refresh, or summarize download completeness without exposing mailbox credentials.
---

# RLD Mail Archive

## Overview

Use this skill to turn incoming wind mast `.rld` email attachments into a clean raw-data archive. Prefer IMAP over POP3, keep mail access read-only, store credentials outside notes and scripts, archive by the first six filename characters, and write a manifest for traceability.

## Agent Entry Points

- Use `SKILL.md` as the canonical runtime instruction file.
- Use the YAML frontmatter `name` and `description` to decide whether the skill applies.
- Use `agents/openai.yaml` only for Codex/OpenAI UI metadata; do not require other agents to parse it.
- If an agent supports generic skill manifests, read `skill.json` for package metadata, then load `SKILL.md`.

## Safety Rules

- Never write real mailbox passwords, app passwords, authorization codes, customer mailboxes, project names, or site names into notes, scripts, manifests, or chat output.
- Use placeholders such as `<MAIL_USER>`, `<MAIL_APP_PASSWORD>`, `<PROJECT_DIR>`, and `<TOWER_PREFIXES>` in documentation.
- Load credentials from environment variables or a local ignored secrets file. Prefer `RLD_MAIL_USER` and `RLD_MAIL_PASS`.
- Treat `.rld` files as raw measurement evidence: append and copy only; do not delete or rewrite historical source files during download.
- Use IMAP read-only access where possible and avoid marking messages as read.

## Required Inputs

Collect these before downloading:

| Item | Use | Safe representation |
| --- | --- | --- |
| Mailbox account | IMAP login user | `<MAIL_USER>` or `RLD_MAIL_USER` |
| Mailbox app password | IMAP login secret | `RLD_MAIL_PASS`; never print it |
| IMAP server and port | Mail connection | e.g. provider host plus SSL port |
| Tower prefixes | Filter and archive targets | comma-separated six-digit prefixes |
| Output directory | RLD archive root | `<PROJECT_DIR>/rld_by_prefix` |
| Search start date | Incremental retrieval | IMAP date such as `01-Jun-2026` |
| Manifest path | Traceability | `<OUT_DIR>/download_manifest.csv` |

## Archive Layout

Use this standard structure:

```text
<PROJECT_DIR>/
|-- download_recent_rld.py
|-- mail_attachment_tool.py
`-- rld_by_prefix/
    |-- <TOWER_PREFIX_1>/
    |   |-- <TOWER_PREFIX_1>_YYYY-MM-DD_HH.MM_xxxxxx.rld
    |   `-- ...
    |-- <TOWER_PREFIX_2>/
    `-- download_manifest.csv
```

Archive rules:

- Save only attachments with `.rld` extension, case-insensitive.
- Use the first six filename characters as the tower prefix unless the user provides a different rule.
- Save only files whose prefix is in the approved tower list.
- Create one folder per tower prefix under `rld_by_prefix/`.
- Skip an existing file when name and size match.
- When a same-name file has a different size, save it with a conflict suffix and flag it for manual review.
- Do not delete files that are absent from the latest email search.

## Manual Update Workflow

1. Inspect current archive status.
   - Count `.rld` files per tower folder.
   - Identify the latest filename and latest date per tower.
   - Check for missing tower folders, zero-byte files, and filenames whose prefix does not match the folder.

2. Choose the mail search start date.
   - If all tower latest dates match, search from that date or the next day.
   - If tower latest dates differ, search from the earliest latest date and rely on deduplication.
   - If archive state is uncertain, search the recent 30 days and let existing files be skipped.

3. Run or create the downloader.
   - Prefer an existing project script if available.
   - Connect via IMAP over SSL.
   - Send a normal client identification command if the provider rejects generic automated clients.
   - Read messages without changing their read/unread status.
   - Decode MIME attachment filenames robustly.
   - Filter to `.rld` attachments and approved tower prefixes.
   - Write a manifest row for every attachment considered.

4. Record results.
   - Report checked mail count, matched message count, RLD attachment count, saved count, skipped count, conflict count, manifest path, and any exceptions.
   - Summarize by tower: total files, newly saved files, latest file, latest date, and notes.

## Command Templates

Use placeholders in shared documentation. Do not replace them with real secrets in checked-in files.

macOS/Linux:

```bash
export RLD_MAIL_USER="<MAIL_USER>"
export RLD_MAIL_PASS="<MAIL_APP_PASSWORD>"
python download_recent_rld.py \
  --since <DD-Mon-YYYY> \
  --out rld_by_prefix \
  --prefixes "<TOWER_PREFIX_1>,<TOWER_PREFIX_2>"
```

Windows PowerShell:

```powershell
$env:RLD_MAIL_USER="<MAIL_USER>"
$env:RLD_MAIL_PASS="<MAIL_APP_PASSWORD>"
python download_recent_rld.py --since <DD-Mon-YYYY> --out rld_by_prefix --prefixes "<TOWER_PREFIX_1>,<TOWER_PREFIX_2>"
```

## Manifest Columns

Use UTF-8 CSV. Include these fields when possible:

- `run_timestamp`
- `mailbox_hash` or safe mailbox label, not the raw address when sharing
- `message_uid`
- `message_date`
- `message_subject_redacted`
- `attachment_name`
- `tower_prefix`
- `target_path`
- `attachment_size`
- `status`: `saved`, `skipped_existing`, `conflict_saved`, `ignored_non_rld`, `ignored_prefix`, or `error`
- `error`

Redact subjects if they include project names, customer names, site names, phone numbers, or other identifiers.

## QA Checklist

Before declaring the archive updated, verify:

- Every configured tower prefix has a folder.
- Newly saved files all end with `.rld`.
- Each file's first six characters match its containing folder.
- No zero-byte files were saved.
- No unapproved tower prefixes were downloaded.
- Existing files were skipped rather than overwritten.
- Same-name size conflicts are flagged.
- The manifest was updated.
- Missing days or delayed tower uploads are noted for follow-up.

## Common Issues

| Issue | Likely cause | Response |
| --- | --- | --- |
| POP3 quota or traffic limit | POP3 polling or frequent client pulls | Switch to IMAP and reduce automated frequency |
| Unsafe login warning | Provider rejects generic client identity | Send a standard client ID after IMAP login if supported |
| Login failure | Expired app password or wrong account | Ask user to refresh credentials; never request the secret in chat unless necessary |
| Mail exists but no attachment | Sender omitted files or MIME parsing missed parts | Inspect MIME structure and attachment names |
| Attachment not recognized | Encoded filename or unusual extension case | Decode filename headers and normalize extension |
| Duplicate files | Search range overlaps existing archive | Keep existing matching file and log skipped status |
| Tower missing dates | Sender delay, outage, or changed subject/filename | Trace by manifest, subject, and date; record the gap |

## Daily Automation

When scheduling a recurring update:

- Run at most daily unless the user gives a reason for higher frequency.
- Compute the earliest latest archive date across towers and search from there.
- Use the same deduplication and conflict behavior as manual runs.
- Write a concise run summary: total new files, per-tower new counts, latest date, status, and exceptions.
- Keep secrets in the scheduler's protected environment, not in the task command text if the scheduler exposes history.

## Downstream Handoff

After successful archive update, guide the user toward the next measurement-data step:

- Import `.rld` files into the chosen wind data processing software.
- Check per-tower continuity and channel metadata.
- Export a unified time series.
- Run reasonableness checks, missing-data analysis, and interpolation.
- Preserve the raw RLD archive as the immutable source.
