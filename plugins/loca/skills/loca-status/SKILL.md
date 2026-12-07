---
name: loca-status
description: Confirm the MCP connection to LocaGlint and show the project context and per-language progress (keys, translated, missing, approved). Run it first before localization work, whenever you need to check which project / role / source language / approval setting you are operating under, to see how far each language is, or to troubleshoot a broken or wrong connection.
---

# loca-status

Confirm you are connected to the right LocaGlint project, read the current context, and show how far
each language is. This is the orientation / health-check entry point.

## Steps

1. Call `loca_whoami`. A successful response means the MCP server is connected and your token authenticated.
   It returns:
   - `projectId` — the project you are operating on (from `.locaglint.json` / `LOCAGLINT_PROJECT_ID`).
   - `role` — your role on this project; it gates actions:
     - `contributor` — adds keys and writes translations (typically the developer running Claude Code);
     - `reviewer` — reviews translations and approves languages in the Web UI;
     - `admin` — everything a reviewer can do, plus members and project settings;
     - `viewer` — read-only.
     Only `reviewer` and `admin` may approve languages.
   - `sourceLangCode` — the source language (e.g. `en`); parse-for-init / translate / render all key off this.
   - `requireApproval` — if `true`, translations must be approved **per language** (by a `reviewer` or `admin` in the Web UI) before `loca-render` will export that language; a `contributor` (and the AI working with their token) can only `loca_request_review`.
2. Call `loca_get_progress`. It returns `totalKeys` and, for every target language, `translated`,
   `missing`, `percent` and `approved` (+ `approvedAt`). The counts are computed by the platform —
   **report them as returned; do not recount or estimate from `loca_list_strings`.**
3. Optionally call `loca_list_projects` to list every project this token can access (useful when the project id looks wrong).

## Output

A short "connected, here is your context" summary (`projectId`, `role`, `sourceLangCode`,
`requireApproval`, one line each), then a table with one row per language:

| Language | Translated | Missing | Approved |
|---|---|---|---|
| ja | 40 / 40 (100%) | 0 | yes (date) |

Point out what is next for each language: missing keys → `loca-translate`; translated but not approved
→ a `reviewer` or `admin` approves it in the Web UI; approved → ready for `loca-render`.

## If it fails

- **No `loca_*` tools available, or the call errors** → the MCP server is not connected. Check that `.mcp.json` has `env.LOCAGLINT_TOKEN` filled in and `.locaglint.json` has the `projectId`, then reopen / reload the MCP client so it re-reads `.mcp.json`.
- **401 / unauthorized** → the token is wrong or revoked; issue a new one on the platform's API Tokens page and update your environment.
- **Unexpected `projectId`** → the config points at a different project than intended; fix `projectId` in `.locaglint.json`.

## Boundaries

- Read-only: this skill only inspects context and progress (`loca_whoami` / `loca_get_progress` / `loca_list_projects`) — it never writes.
- Run this first, or any time you want to re-check context. The lifecycle skills follow: loca-init → loca-glossary → loca-sync → loca-translate → loca-render.
