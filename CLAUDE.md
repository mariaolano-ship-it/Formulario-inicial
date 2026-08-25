# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single static HTML page (`index.html`) implementing a student intake form ("Formulario de Alumnos") for María & la IA, a Spanish AI training/consulting business. Students fill in personal info, current AI experience level, and course expectations; on submit, the data is POSTed directly to an Airtable base from the browser.

There is no build system, package manager, dependency list, test suite, or linter in this repo — it's a single self-contained HTML file with inline `<style>` and `<script>`.

## Development workflow

- Edit `index.html` directly (HTML, CSS, and JS all live in this one file).
- To preview, open `index.html` in a browser, or serve the directory with any static file server (e.g. `python3 -m http.server`) — no build step is required.
- There are no automated tests. Verify changes manually by loading the page, filling out the form, and confirming the Airtable submission succeeds (check the Network tab for the POST to `api.airtable.com`) and that validation/success states render correctly.

## Architecture (single file: `index.html`)

The page is a state machine over three mutually exclusive screens, toggled via CSS classes rather than routing:
- `#configScreen` — shown on first load in any browser that has no token saved yet. Collects the visitor's Airtable Personal Access Token and stores it in `localStorage` (key `formularioInicial_airtableToken`) via `guardarToken()`.
- `#formInner` — the actual 4-section form: `01 Datos personales`, `02 Empresa y puesto`, `03 Tu relación con la IA`, `04 Expectativas del curso`. Shown once a token is present in storage.
- `#successScreen` — shown after a successful submission.

Key JS functions:
- `getToken()` / `guardarToken()` / `resetToken()` — read/write/clear the Airtable token in `localStorage`; `mostrarConfig()` / `mostrarFormulario()` switch screens accordingly. `resetToken()` is wired to the "⚙️ Cambiar configuración" link.
- `validar()` — required-field + email-format validation, returns an error string or `null`.
- `getHerramientas()` — collects the checked "herramientas de IA" checkboxes into an array.
- `enviarFormulario()` — validates, reads the token via `getToken()`, builds the Airtable `fields` payload (Spanish field names must match the Airtable table's column names exactly), and POSTs to `https://api.airtable.com/v0/{AIRTABLE_BASE_ID}/{AIRTABLE_TABLE}` with a Bearer token, then swaps `formInner` for `successScreen`.

Field names sent to Airtable (must stay in sync with the `Participantes` table's columns): `Nombre completo`, `Email`, `Teléfono`, `Empresa`, `Cargo / Puesto`, `Sector`, `Nivel de IA`, `Herramientas conocidas de IA`, `Herramientas que ha usado (detalle)`, `Expectativas del curso`, `Fecha de registro`.

Visual design uses CSS custom properties defined in `:root` (`--menta`, `--bosque`, `--crema`, `--miel`, etc.) for the brand palette, and the Outfit Google Font.

## Security note — client-side token, and old exposed token

`AIRTABLE_BASE_ID` and `AIRTABLE_TABLE` are non-secret constants at the top of the `<script>` block; the token itself lives only in each visitor's own `localStorage`, never in the code. Never hardcode `AIRTABLE_TOKEN` (or any other secret) back into this file.

Note this doesn't make the token safe from the page's *own* visitor: whoever enters a token into `#configScreen` can see it in that browser's devtools/network requests, so this pattern only prevents the token being public to *everyone who loads the page* (as it was before), not to the person who configured it. If stronger isolation is ever needed, the token would have to move server-side (a small proxy/backend holding it), since a pure static page can't hide a value from its own runtime.

An earlier commit (`f2c543c`, before it was superseded here) hardcoded a real Airtable PAT directly in this file, so it was publicly exposed in both the served page and git history. That token must be revoked in Airtable (airtable.com/create/tokens) if it hasn't been already — it cannot be revoked from this codebase.
