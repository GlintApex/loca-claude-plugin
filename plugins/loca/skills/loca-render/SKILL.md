---
name: loca-render
description: Render platform translations back into the game's localization files (per-language files or a table file, written to a separate output folder; a Unity String Table CSV can be updated in place when explicitly enabled). Prefer the single consolidated command `locaglint-mcp render`, which auto-derives the target directory, source language, approval gating, and per-language completeness — no parameter guessing. What gets exported depends on the project's requireApproval setting.
---

# loca-render

Turn platform translations back into the game's per-language localization files.
**What gets exported depends on the project's `requireApproval` setting:**
- **`requireApproval: false` (default):** all languages' **non-empty** translations
  are exported, regardless of per-language approval state.
- **`requireApproval: true`:** only languages **approved** per-language (by a `reviewer`
  or `admin` in the Web UI) are exported; anything still `pending` is reported, not written.

Render is the exact inverse of parse — the produced files match the original
layout of the project's file format (its profile). **Render ≠ BAKE:** this produces game files from
platform data; any engine build/bake step (files → binary assets) is a separate project-side concern
and is NOT part of this workflow.

## Preferred: one command

```
npx -y -p @glintapex/loca-mcp@1.22.0 locaglint-mcp render [--lang all|<code,code>] [--snapshot <id>]
```

That's it. This single command does the whole pipeline in-process and writes the
files — **you don't pass `--dir`, `--out`, `--source-lang`, or approval flags.** It:

1. Reads the file format (`profileModule`, set up by `loca-init`) and `renderOutDir` from the
   project-root `.locaglint.json` (default `localization/out/`) and uses that folder as the
   output dir. It **refuses to overwrite the source** (`sourcePath` in `.locaglint.json`, recorded by
   `loca-init`) unless `"renderInPlace": true` is set or `--in-place` is passed. When a table format
   such as `unity-csv` renders into a folder that already has the file, it **updates it in place**:
   the file name, column order, Unity `Id` and comment columns, and languages that are
   not being rendered stay exactly as they were; only the rendered languages' cells are replaced,
   new languages become new columns and new keys are appended. Profiles whose
   files carry language metadata (fonts / display names) also derive the language table
   from the existing files there; other profiles take it from the project's platform languages.
2. Reads the platform **source language** and **requireApproval** from `/context` —
   so the source-side text lands in the right file automatically.
3. Under `requireApproval: true`, restricts output to **approved** languages and
   reports the `pending` ones.
4. Exports the data (server already gates by approval) and renders each candidate
   language **per key**: an untranslated key is simply **omitted from that language's
   file, and the language still renders** (no more all-or-nothing skip when one key
   is missing). Only a language with **zero** translated keys is skipped (no empty
   file written). Partially rendered languages report how many keys were omitted.
   Profiles whose format requires every language file to carry the same keys write an empty
   string `""` for an untranslated key instead of omitting it; `sync` skips empty strings, so
   re-syncing the rendered files never writes them back as translations.
5. Writes the files (one per language, or the single table file) and prints a summary.

Options (all optional):
- `--lang all` (default) or a comma-separated subset, e.g. `--lang zh-CN,ja-JP`.
- `--snapshot <id>` — render a frozen version (from a prior `loca_create_snapshot`)
  instead of the live table.
- `--dir` / `--out` / `--source-lang` — advanced overrides; normally omit them, the
  command derives them.

Auth comes from the same env the MCP server uses (`LOCAGLINT_*`), exactly like
`locaglint-mcp sync`. No temp file, no per-file writing through the LLM.

**Never write or patch the localization files yourself** from `loca_export_approved` data
(for example with a script you write, or by editing the CSV). Translations must reach the game
files only through `locaglint-mcp render` or `locaglint-profile render`, so nothing is retyped by
the AI. If render reports that no profile is configured, run the format step of `loca-init`; if it
fails for another reason, report the error to the user instead of working around it.

## Reading the summary

The command prints:
- `languages: …` / `wrote N file(s): …` — the languages rendered and the files written.
- `not approved yet, skipped: …` — under `requireApproval`, languages still pending review
  (not rendered). Tell the user to approve them in the Web UI (a `contributor`
  and the AI can only `loca_request_review`).
- `partially translated (… N written / M missing …)` — the language rendered, but M keys have
  no translation yet; translate them (loca-translate / loca-sync) and re-render to fill them in.
- `no translations yet, skipped: …` — a language with zero translated keys; nothing written for
  it. Translate it first, then render.

## Inspecting the data (not for writing files)

To look at what would be exported, without writing anything:

1. `loca_get_review_status({ lang? })` — per-language approval.
2. `loca_export_approved({ lang: <code>|"all", snapshot? })` — the exported entries.

Do not turn this output into game files yourself, and do not save it to a file for
`locaglint-profile render --approved`: both would route the translations through the AI.
Writing files is `locaglint-mcp render`'s job (it calls the same `render` conversion in-process).

## File format (profile)

The file format is the project's **profile**: a built-in format (`unity-csv`, `i2-csv`, `godot-csv`,
`gridly-csv`, `csv`, `json-flat`, `json-nested`, `next-intl`) or a custom profile module, stored as
`"profileModule"` in `.locaglint.json` by `loca-init` (or given via `LOCAGLINT_PROFILE_MODULE` /
`--profile-module`). If a command reports that no profile is configured, run the format step of
`loca-init` (detect → confirm with the user → store) and render again.

**Trust model:** loca tools execute the profile code that the repository's `.locaglint.json` points to, just like
eslint or vite configs. Do not run them in a repository you don't trust. In `.locaglint.json`, `profileModule` may
only be a built-in format name, a `./relative` path inside the repository, or an npm package installed in the
repository; absolute paths, URLs and `data:` are rejected. Before loading external code the tools print
`loading profile module: …` to stderr.

## Boundaries

- Under `requireApproval: true`, never render an unapproved language — approval is
  per-language, controlled in the Web UI. The consolidated command enforces this.
  **Approval gating and translation completeness are separate concerns**: unapproved
  → the whole language is skipped (`pending`); approved but missing a few keys →
  per-key partial render.
- **Render is a full regen from platform data, NOT a local merge.** Old keys' text
  already lives on the platform, so a full regen writes them back automatically — no
  need to hand-merge a new batch into the old JSON. Conversely, **keys deleted
  (soft-deleted) on the platform disappear from local files** on the next render:
  render output = the platform's current live key set. Just run `render` for an
  incremental batch.
- Render = translations → game files. It is NOT an engine build/bake step (files → binary assets).
- All data reads go through the platform data plane; the profile step only converts
  format.
