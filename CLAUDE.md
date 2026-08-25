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
- `#configScreen` — a config/onboarding screen (markup + styles exist, but `mostrarFormulario()` currently forces the form to show immediately on load, so this screen is effectively dead code / not reachable through normal use).
- `#formInner` — the actual 4-section form: `01 Datos personales`, `02 Empresa y puesto`, `03 Tu relación con la IA`, `04 Expectativas del curso`.
- `#successScreen` — shown after a successful submission.

Key JS functions:
- `validar()` — required-field + email-format validation, returns an error string or `null`.
- `getHerramientas()` — collects the checked "herramientas de IA" checkboxes into an array.
- `enviarFormulario()` — validates, builds the Airtable `fields` payload (Spanish field names must match the Airtable table's column names exactly), and POSTs to `https://api.airtable.com/v0/{AIRTABLE_BASE_ID}/{AIRTABLE_TABLE}` with a Bearer token, then swaps `formInner` for `successScreen`.
- `resetToken()` / `guardarToken()` — referenced by the config screen's UI (change/save token) but not central to the current submit flow since the token is hardcoded (see Known issue below).

Field names sent to Airtable (must stay in sync with the `Participantes` table's columns): `Nombre completo`, `Email`, `Teléfono`, `Empresa`, `Cargo / Puesto`, `Sector`, `Nivel de IA`, `Herramientas conocidas de IA`, `Herramientas que ha usado (detalle)`, `Expectativas del curso`, `Fecha de registro`.

Visual design uses CSS custom properties defined in `:root` (`--menta`, `--bosque`, `--crema`, `--miel`, etc.) for the brand palette, and the Outfit Google Font.

## Known issue — exposed Airtable credential

`AIRTABLE_TOKEN`, `AIRTABLE_BASE_ID`, and `AIRTABLE_TABLE` are hardcoded as JS constants near the top of the `<script>` block. This directly contradicts the `#configScreen` copy, which tells the user the token "se guarda en tu navegador y nunca aparece en el código" (is saved in your browser and never appears in the code). In reality:
- The token is plaintext in the publicly served HTML (visible via view-source) and in git history.
- Anyone can extract it and write to the Airtable base.

Do not add further secrets to this file. If asked to fix credential handling, the token needs to be moved out of client-side code entirely (e.g. behind a serverless proxy/backend that holds the token server-side), since a pure static HTML page cannot keep a write-capable Airtable token secret from its own visitors — client-side `localStorage`, as the dead config screen implies, would only hide it from the source but not from the page's own runtime/network requests.
