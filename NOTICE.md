# Attribution & third-party notices

DeepCW Desktop is an unofficial desktop wrapper and is not affiliated with the
original author.

## Model files are NOT distributed

At the request of the DeepCW author (**e04**), the model files previously kept
in `app/public/models/` have been removed from this repository, from the entire
Git history, and from every published release asset.

- This project does **not** redistribute the models.
- Obtain them from the author's official channels:
  - <https://github.com/e04/web-deep-cw-decoder>
  - <https://github.com/e04/deepcw-engine>
- The decoder engine (`app/public/engine/`) remains the official unmodified
  WASM engine (AGPL-3.0; © 2026 e04).

## Application code

Everything else (Electron shell, UI, CAT control, WSJT-X UDP, N1MM UDP
listener, i18n, build/signing scripts) is released under the GNU Affero General
Public License v3.0 — see [LICENSE](LICENSE).

## Third-party libraries

Electron, React, Mantine, serialport (MIT); Roboto Mono (SIL OFL 1.1);
Vite, TypeScript, electron-builder (MIT).
