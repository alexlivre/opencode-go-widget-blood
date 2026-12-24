# Third-party notices and credits

OpenCode Go Blood Widget's original source code and documentation are licensed under the
MIT + NO CLAUDE License (MITNC-1.0); see [`LICENSE`](LICENSE). Third-party components are
not vendored in this repository and remain under their own licenses.

## Blood

- **What:** the Blood programming language, compiler, standard library and the first-party
  `ui` and `http` packages used by the widget.
- **Version:** `0.0.22` (pinned in `package.lock` to commit
  `0d07ddcf89721ce27cff19f8a346029fc0f28937`, tag `v0.0.22`).
- **License:** MIT — Copyright (c) 2026 Anomaly.
- **Source:** <https://github.com/anomalyco/blood> · <https://blood-lang.org/>
- **License text:** <https://github.com/anomalyco/blood/blob/v0.0.22/LICENSE>

## wgpu-native

- **What:** native WebGPU rendering backend required by Blood's `pkg/ui` on Linux.
  It is a build/runtime dependency downloaded separately from the official release; it is
  not included in this repository.
- **Version:** `v29.0.1.1` (`wgpu-linux-x86_64-release.zip`, SHA-256
  `95a4d90c071005a98d03eab348beaa6b07e16eb00d1dcdb9f8348f75eb97ec5a`).
- **License:** Apache License 2.0 (`LICENSE.APACHE`) and MIT (`LICENSE.MIT`) for the
  gfx-rs developers' components.
- **Source:** <https://github.com/gfx-rs/wgpu-native> · release
  <https://github.com/gfx-rs/wgpu-native/releases/tag/v29.0.1.1>
- **License texts:**
  <https://github.com/gfx-rs/wgpu-native/blob/v29.0.1.1/LICENSE.APACHE> ·
  <https://github.com/gfx-rs/wgpu-native/blob/v29.0.1.1/LICENSE.MIT>

If you redistribute a compiled binary linked against wgpu-native, include the Apache-2.0
license and any notices required by wgpu-native and its dependencies.

## OpenCode Go API and documentation

- **What:** the OpenCode Go quota endpoint (`/inference/go/v1/usage`), model catalog
  endpoint (`/inference/go/v1/models`) and their documentation. No OpenCode source code is
  included in this repository.
- **Service / docs:** <https://opencode.ai/docs/console/go/> ·
  <https://opencode.ai/docs/console/api/models/> ·
  <https://opencode.ai/docs/console/api/inference/>
- **OpenCode project:** <https://github.com/anomalyco/opencode> (MIT)

Use of the OpenCode Go API is subject to OpenCode's applicable terms.

## License text

- **MIT + NO CLAUDE License (MITNC-1.0), SPDX `LicenseRef-MITNC-1.0`** — created by
  [The Shop](https://github.com/the-shop/mitnc) / [@lotar_vk](https://x.com/lotar_vk).
  The text in [`LICENSE`](LICENSE) is the frozen `v1.0` text with the copyright line
  adapted to this project's author:
  <https://github.com/the-shop/mitnc/tree/v1.0>.

## Development tooling

- Initial implementation built with AI coding assistance in
  [OpenCode](https://github.com/anomalyco/opencode) (DeepSeek V4.1 Flash).

## Trademarks and desktop assets

OpenCode, OpenCode Go, Blood, Pop!_OS, COSMIC and other names or marks mentioned here are
the property of their respective owners. The screenshots were captured on a Pop!_OS 26.04
COSMIC desktop; its wallpaper, icons and taskbar belong to their respective owners.
