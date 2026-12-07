---
name: loca-init
description: Use to bootstrap a LocaGlint project from the project's source-language localization file — identifies the file format (Unity String Table CSV, I2, Godot, Gridly, generic CSV, JSON, next-intl), stores it in the project config after the user confirms, and creates/updates string keys (with source-language defaults) on the platform. Run this first, before glossary/sync/translate.
---

# loca-init

Seed the platform's string table from the project's existing source-language file. You
convert the local game file to platform-shaped key rows with the profile CLI, then write
them through the MCP data plane. You never touch bytes through MCP, and you never call
the API through the CLI — format conversion and data writes stay separate.

## Inputs
- Path to the project's existing source-language localization file, e.g. a Unity String
  Table CSV (`Assets/Localization/Tables/UI Text.csv`) or `localization/en.json`.

## Steps
0. If the project root has no `.locaglint.json` yet (typical right after installing the
   Claude Code plugin, which already provides the skills and MCP config), scaffold only the
   project config:
   ```
   npx -y -p @glintapex/loca-mcp@1.22.0 locaglint-mcp init --no-skills --no-mcp
   ```
   Without the plugin, drop both flags to also write `.mcp.json` and copy the skills.
1. Confirm context with `loca_whoami` (project + write permission). It also returns
   `sourceLangCode` and `requireApproval` — use them to pick the source file below and
   to know the review path later skills will follow.
2. **Pick the file format** (once per project). If `.locaglint.json` already has
   `"profileModule"`, use it and go to step 3. Otherwise identify the format:
   ```
   npx -y -p @glintapex/loca-mcp@1.22.0 locaglint-profile detect <sourceFile>
   ```
   It prints JSON: `candidates` (built-in formats with a confidence) and `suggestion`
   (`profileModule`, a `renderOutDir` and the `sourcePath`). Tell the user the suggested format and output
   folder in one short message and **ask them to confirm** before changing anything. Once
   they confirm, store the settings:
   ```
   npx -y -p @glintapex/loca-mcp@1.22.0 locaglint-mcp init --no-skills --no-mcp --profile <format> --render-out-dir <dir> --source-path <sourcePath>
   ```
   (This only updates `profileModule` / `renderOutDir` / `sourcePath` in `.locaglint.json`; it never
   overwrites other files. `loca-render` refuses to overwrite `sourcePath`.)
3. Convert the source file into key rows with the profile CLI:
   ```
   npx -y -p @glintapex/loca-mcp@1.22.0 locaglint-profile parse-for-init <sourceFile> --source-lang <sourceLangCode>
   ```
   This prints `{ "entries": [ { "key", "source", "namespace": "label" }, ... ] }`.
   The CLI does format conversion only — no network, no database, no AI. Which column or
   file counts as "source" is decided by the project's `sourceLangCode`, never hardcoded
   to English. This skill is a **freeze-point action**: it seeds keys once at bootstrap
   and is not a continuous sync — ongoing key growth during development is captured later
   via `loca-sync`'s `DevelopingKeys.txt` flow at the next freeze point.
4. Pass that `entries` array to `loca_upsert_keys` to batch-create/update keys with
   their source-language default (`source`). The platform assigns stable row IDs; keys
   are matched by their business `key`.

**Never parse the localization file yourself** (reading CSV/JSON by hand and building
`entries`). The profile CLI handles quoting, escaping, duplicate keys and language codes
deterministically. If `detect` finds no format, or the user says the suggestion is wrong
and none of the built-in formats below fits, stop and ask which profile module the
project uses.

## Built-in formats

| Format | Files |
|---|---|
| `unity-csv` | Unity Localization String Table Collection CSV export (`Key, Id, Shared Comments, English(en), …`) |
| `i2-csv` | I2 Localization CSV export |
| `godot-csv` | Godot translation CSV (`keys, en, ja, …`) |
| `gridly-csv` | Gridly grid CSV export |
| `csv` | Generic CSV with a key column and one column per language |
| `json-flat` / `json-nested` | One JSON file per language, flat keys or nested objects |
| `next-intl` | next-intl message files (`messages/<lang>.json`) |

**Output folder (`renderOutDir`).** The suggestion is a separate `out/` folder next to the
source (e.g. `localization/out/`), so rendering never overwrites the source file. Copy or
point your build at the rendered files. If the format is meant to be updated in place (a
Unity String Table CSV in `Assets/Localization/Tables/`, where the render keeps the `Id` and
comment columns), set `renderOutDir` to the source folder **and** add `"renderInPlace": true`
to `.locaglint.json` (or pass `--in-place` to `render`) — otherwise render refuses to write
over `sourcePath`.

## File format (profile)

The file format of your game's localization files is handled by a **profile**: one of the built-in
formats above, or a custom profile module (npm package or `./path` in the repository). It is configured
once per project as `"profileModule"` in `.locaglint.json` (step 2), or with the `LOCAGLINT_PROFILE_MODULE`
env var / `--profile-module <module>` flag. If a command reports that no profile is configured, run step 2.

**Trust model:** loca tools execute the profile code that the repository's `.locaglint.json` points to, just like
eslint or vite configs. Do not run them in a repository you don't trust. In `.locaglint.json`, `profileModule` may
only be a built-in format name, a `./relative` path inside the repository, or an npm package installed in the
repository; absolute paths, URLs and `data:` are rejected. Before loading external code the tools print
`loading profile module: …` to stderr.

## Output
- Number of keys created vs. updated, and a short diff of what changed.

## Boundaries
- File-format specifics live in the CLI and the project's profile, not in MCP calls.
- Do not invent translations here — this seeds source/keys only.
