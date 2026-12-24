# OpenCode Go Blood Widget

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
[![Blood v0.0.22](https://img.shields.io/badge/Blood-v0.0.22-blue.svg)](https://github.com/anomalyco/blood)
[![Tests: 58 passing](https://img.shields.io/badge/tests-58%20passing-brightgreen.svg)](#status)

A local, always-visible HUD written in [Blood](https://github.com/anomalyco/blood) for Pop!_OS 26.04 LTS (COSMIC/Wayland). It shows your OpenCode Go quota — 5-hour, weekly and monthly windows — and watches the Go model catalog for new models, removed models, monthly credit changes (`go.monthly_usage`) and price changes (`cost`). The API key can be added, replaced and removed from inside the app.

<p align="center">
  <img src="assets/screenshots/standard-70.png" alt="Standard layout at 70% opacity" width="360">
  <img src="assets/screenshots/compact-70.png" alt="Compact layout at 70% opacity" width="320">
</p>
<p align="center"><em>Standard layout (360×512) and compact layout (328×232), both at 70% opacity.</em></p>

## On the desktop

<img src="assets/screenshots/desktop-standard-70.png" alt="Standard layout on the Pop!_OS COSMIC desktop" width="100%">
<p align="center"><em>Standard layout in the top-right corner on Pop!_OS 26.04 (COSMIC/Wayland).</em></p>

<img src="assets/screenshots/desktop-compact-70.png" alt="Compact layout on the Pop!_OS COSMIC desktop" width="100%">
<p align="center"><em>Compact layout in the top-right corner.</em></p>

## Features

- **Quota HUD** — always-on-top layer-shell panel with three meters: 5 hours (`rolling`), weekly and monthly, with percentage, progress bar, status, reset time, last update and error/offline handling.
- **Catalog change watcher** — polls the public Go model catalog, stores a baseline and raises local alerts for added/removed models, credit changes (`go.monthly_usage`) and price changes (`cost`). Keeps the 50 most recent events, an unread counter and a **Visto** button; the first baseline is silent.
- **Two layouts** — standard 360×512 and compact 328×232 (5 hours full width on top, weekly/monthly side by side, catalog status line). **Mini**/**Normal** toggles the layout live without reopening the window.
- **Translucent theme and opacity** — slate palette, colour-coded quota cards and an opacity slider (35–100%, 5% steps, default 92%). Only backgrounds, cards and borders change alpha; text stays opaque.
- **Move anywhere** — drag the **Mover** handle and release; the position is saved and restored on the next start. The move is applied on release because `pkg/ui v0.0.22` cannot reposition an existing layer surface in place.
- **In-app API key** — masked dialog to add, replace or remove the key; the saved key is stored separately from `state.json` with `0600` permissions and takes precedence over `OPENCODE_API_KEY`.
- **Local-first state** — `state.json` and `ui_prefs.json` live under XDG state, are written atomically and never contain the key. No telemetry; network access is limited to `opencode.ai`.

## Status

**Implemented and verified on 2026-12-24** against Blood `v0.0.22` on Pop!_OS 26.04 (COSMIC/Wayland): `blood check`, **58 tests** and the build pass. Live runs wrote the real catalog baseline (42 models) and diff events, the key saved through the app loaded real `/usage` data, and real screenshots show both layouts, 70–90% opacity, a saved position and live resizing. Evidence is in [docs/research/blood-widget.md](docs/research/blood-widget.md) (S18–S21).

Real pointer interactions in the COSMIC session (clicking **Chave**/**Remover chave salva**/**Cancelar**, **Visto**, **Fechar**, **Mini**/**Normal**; dragging the opacity slider and the **Mover** handle; a live catalog-change alert) remain a manual checklist item, **S-4b** in [docs/DECISIONS.md](docs/DECISIONS.md). The corresponding message, state, persistence, drag-routing and layout paths are covered by unit, headless-UI, stub-worker and filesystem tests.

## Requirements

- Pop!_OS 26.04 LTS / COSMIC on Wayland, with a Vulkan driver (Mesa works).
- Blood `0.0.22` installed with the official installer (`tools/install/install.sh`, into `~/.blood`). Upstream: <https://github.com/anomalyco/blood> · <https://blood-lang.org/>.
- `clang` ≥ 19 and development headers for Wayland, XCB, xkbcommon, FreeType, HarfBuzz and Fontconfig.
- `wgpu-native v29.0.1.1` (`wgpu-linux-x86_64-release.zip`, SHA-256 `95a4d90c071005a98d03eab348beaa6b07e16eb00d1dcdb9f8348f75eb97ec5a`) unpacked locally, plus a `BLOOD_CC` wrapper with `-DUI_LINUX_HAS_WGPU=1`, `-I…/include` and `-L…/lib -Wl,-rpath,…/lib` (example in the upstream [`pkg/ui/README.md`](https://github.com/anomalyco/blood/blob/v0.0.22/pkg/ui/README.md)).

## Build and run

```sh
export PATH="$HOME/.blood/bin:$PATH"
export BLOOD_CC=/path/to/wgpu-cc

blood check                                  # typecheck
blood test                                   # 58 tests
blood build opencode_go_widget_blood.main -o ./opencode-go-widget-blood
./opencode-go-widget-blood                   # first start without a key opens the "Chave da API" dialog
```

On the first start, if there is no saved key and no `OPENCODE_API_KEY` in the environment, the widget opens the **OpenCode Go Blood Widget — Chave da API** dialog (a normal window with keyboard input).

## API key from the app

1. Paste the key into the masked field (`*`) and click **Salvar**. The widget writes `api_key` to `${XDG_STATE_HOME:-$HOME/.local/state}/opencode-go-widget-blood/api_key` with permission `0600` (directory `0700`), starts the worker and opens the HUD.
2. The **Chave** button in the HUD closes the HUD, reopens the dialog and recreates the HUD and worker with the resolved key. **Remover chave salva** deletes `api_key` and falls back to the environment, if present; **Cancelar** (or `Escape`) changes nothing.
3. Precedence: key saved by the widget > `OPENCODE_API_KEY` from the environment. The environment key still works (`OPENCODE_API_KEY=… ./opencode-go-widget-blood`), skips the dialog and is never written by the app.

The UI labels are in Brazilian Portuguese: **Mover** = Move, **Chave** = Key, **Mini**/**Normal** = Compact/Standard, **Visto** = Mark as seen, **Fechar** = Close, **Opacidade** = Opacity, **Salvar** = Save, **Cancelar** = Cancel, **Remover chave salva** = Remove saved key.

## Appearance, compact mode and position

- **Mover** — drag the handle in the header and release; the HUD closes and reopens at the new position. The position is saved for future starts; without a saved position the HUD opens in the bottom-right corner (12 pt margin). `pkg/ui v0.0.22` cannot move a live layer surface on Wayland, so the move is applied on release.
- **Mini / Normal** — switch between the standard layout (360×512, with quota cards and the catalog-change list) and the compact layout (328×232, with **5 horas** full width on top, **Semanal** and **Mensal** side by side and a catalog status line). The switch resizes the HUD live, without reopening.
- **Opacidade** — drag the slider at the bottom (35–100%, 5% steps, default 92%). Only the background, cards and borders become translucent; text stays opaque. Transparency uses Wayland's `SurfaceMode.FloatingPanel`.
- Preferences (`opacity`, `compact`, `x`, `y`) are stored in `${XDG_STATE_HOME:-$HOME/.local/state}/opencode-go-widget-blood/ui_prefs.json` (`0600`), separate from `state.json` and `api_key`, and persisted by the worker. To restore defaults (92%, standard layout, bottom-right corner), delete `ui_prefs.json` with the widget closed; `state.json` and `api_key` are untouched.

## Local state

Runtime files live in `${XDG_STATE_HOME:-$HOME/.local/state}/opencode-go-widget-blood/` (`0700`):

| File | Contents |
|---|---|
| `state.json` (`0600`) | Catalog snapshot, last 50 events and `ack_seq`. Delete it with the widget closed to reset the catalog baseline. |
| `ui_prefs.json` (`0600`) | `schema_version: 1`, `opacity`, `compact`, optional `x`/`y`. Delete it with the widget closed to reset UI preferences. |
| `api_key` (`0600`, optional) | API key saved from the in-app dialog. Delete it with the widget closed to forget the saved key. |

`state.json` and `ui_prefs.json` never contain the API key; only the optional `api_key` file does.

## Security and privacy

- The key is sent only in the `Authorization: Bearer …` header of `GET https://opencode.ai/inference/go/v1/usage`. The catalog request `GET https://opencode.ai/inference/go/v1/models` is unauthenticated.
- The key is never written to `state.json`, logs, URLs or rendered text; the dialog always masks it.
- The only network requests are GETs to those two `opencode.ai` endpoints. There is no telemetry.
- The key saved by the widget is opt-in, plain text with `0600` permissions in a `0700` directory. No other credential file is created.
- Blood is pre-alpha and TLS/cryptography in `pkg/http` has not been audited. This is a local/personal tool; there is no lock against two instances.
- External JSON responses are validated; fixed error messages are shown and request bodies, tokens or headers are never logged or rendered.
- **Reset the catalog baseline:** delete `state.json` with the widget closed; `api_key` is untouched.
- **Forget the saved key:** delete `api_key` with the widget closed, or use **Remover chave salva** in the dialog.

## Project layout

| File | Role |
|---|---|
| `package.blood` / `package.lock` | Manifest (`opencode_go_widget_blood`, toolchain `0.0.22`, deps `ui` and `http`) and lock pinned to Blood `v0.0.22` |
| `main.blood` | Entry point: resolves key (file > environment) and preferences, runs the key dialog, loads state, opens the HUD at the saved size/position, applies logical resize/`EV_RESIZE`, starts/joins the worker and reopens on **Chave**/**Mover**; `on_msg` and `on_setup` are pure |
| `types.blood` | `Visão` (including `prefs` and UI flags), `UiError`, HUD messages (tick, drag, compact, opacity), standard/compact sizes, states and `mark_all_seen` |
| `catalog.blood` | Strict parsers, `diff_catalog`, `apply_catalog_fetch`, `state.json` codec/validation |
| `keyfile.blood` | Key validation, `*` mask, masked editing, precedence and `api_key` file (`0600`) |
| `prefs.blood` | UI preferences: `ui_prefs.json` codec/validation, opacity clamp, origin/clamp for position and atomic load/save |
| `worker.blood` | Worker: GETs via `http.Client`, error mapping, `Retry-After`, atomic persistence of `state.json` and `ui_prefs.json`, publication into `Shared<Mutex<Visão>>` |
| `viewmodel.blood` | UTC formatting, `$` values, event labels and unread counts |
| `ui.blood` | Pure HUD rendering for standard/compact layouts (`draw_widget`), theme/opacity, quota cards, catalog/status, **Mover**/**Mini**/**Normal**/**Chave**/**Visto**/**Fechar**, opacity slider and the key dialog (`draw_setup`) |
| `*_tests.blood` | 58 tests: `catalog_tests`, `viewmodel_tests`, `keyfile_tests`, `prefs_tests`, `worker_tests`, `ui_tests`, `main_tests` |
| `assets/screenshots/` | Real COSMIC screenshots shown above |
| `docs/` | Design contract, decisions, research dossier and implementation plan (Brazilian Portuguese) |

## Documentation

The working documents under `docs/` are in Brazilian Portuguese; this README is in English.

| Document | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Working contract, Blood links, invariants, conventions and security rules |
| [docs/design.md](docs/design.md) | Contract: scope, HTTP protocol, data model, HUD/key-dialog interface, security and acceptance criteria |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Numbered decisions (D-1 to D-27) and rationale, plus the residual manual checklist S-4b |
| [docs/research/blood-widget.md](docs/research/blood-widget.md) | Evidence dossier (OpenCode Go APIs, Blood `v0.0.22`, live verification S17–S22) |
| [docs/plans/implementation.md](docs/plans/implementation.md) | Current state, resume protocol, local toolchain and session log |

## License

This project's original source code and documentation are licensed under the **MIT + NO CLAUDE License (MITNC-1.0)**, SPDX identifier `LicenseRef-MITNC-1.0` — see [LICENSE](LICENSE).

- It grants MIT-style permissions to use, copy, modify, merge, publish, distribute, sublicense and sell the work to everyone **except Anthropic, PBC and the other Excluded Parties defined in Section 2** of the license; redistributions and derivative works must keep Section 2.
- It is a **source-available** license, not an OSI-approved open-source or FSF free-software license, because it excludes specific parties. GitHub displays it as `Other`.
- The license text comes from [The Shop's MITNC-1.0](https://github.com/the-shop/mitnc/tree/v1.0) (tag `v1.0`, frozen; the upstream `main` branch has since moved to MITNC-1.1 "No Capture"). The copyright line names this project's author. This is not legal advice.
- Third-party components are not vendored and remain under their own licenses: Blood is MIT and wgpu-native is Apache-2.0. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). When distributing compiled binaries linked against wgpu-native, include the Apache-2.0 license and applicable notices.

## Credits

- **Author / maintainer:** Alex Santos ([alexlivre](https://github.com/alexlivre) · <https://alexlivre.dev/>)
- **Language, compiler, standard library and first-party `ui`/`http` packages:** [Blood](https://github.com/anomalyco/blood) by [Anomaly](https://github.com/anomalyco) — MIT — <https://blood-lang.org/>
- **OpenCode Go API and documentation:** [OpenCode Go](https://opencode.ai/docs/console/go/) by [OpenCode](https://github.com/anomalyco/opencode) — quota endpoint [`/inference/go/v1/usage`](https://opencode.ai/docs/console/api/inference/) and catalog endpoint [`/inference/go/v1/models`](https://opencode.ai/docs/console/api/models/); OpenCode is MIT-licensed
- **GPU rendering backend:** [wgpu-native](https://github.com/gfx-rs/wgpu-native) `v29.0.1.1` by the gfx-rs developers — Apache-2.0 (and MIT components; see upstream `LICENSE.APACHE` and `LICENSE.MIT`)
- **License text:** MIT + NO CLAUDE License (MITNC-1.0) by [The Shop](https://github.com/the-shop/mitnc) / [@lotar_vk](https://x.com/lotar_vk)
- **Development tooling:** initial implementation built with AI coding assistance in [OpenCode](https://github.com/anomalyco/opencode) (DeepSeek V4.1 Flash)
- **Screenshots:** captured on a Pop!_OS 26.04 COSMIC desktop; the wallpaper, icons and taskbar belong to their respective owners. The screenshots contain no API key.

## Core principle

Quota comes only from the official `/inference/go/v1/usage` endpoint; alerts come only from real differences between valid snapshots of the `/inference/go/v1/models` catalog. The key is sent only to `/usage` and never leaves memory except through the `api_key` file (`0600`) that the user saves through the dialog.
