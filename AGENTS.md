# BloodOBS

OBS Studio (libobs + built-in plugins + Studio frontend) implemented in Blood.

- Build/test environment (Windows): source `~/.capy/work/blood-env.sh` to get `blood`,
  `clang.exe`/`lld-link.exe` (LLVM 21.1.8) and `BLOOD_CC` on PATH.
- Inner loop: `blood test` (or `blood test <file>`), then `blood check` and `blood lint`.
- Binary: `blood build bloodobs.app.main -o bloodobs.exe`.
- Language rules: `blood guide language`, `blood guide packages`, `blood guide ui`,
  `blood guide std`; package signatures: `blood map --sig '<pkg>.*'`.
- Reference C sources for this port live in `Q:\obs-studio` (OBS Studio 33.0.1).
- Keep modules small and namespaced after the OBS C counterparts (`obs.*`,
  `obs.video`, `obs.audio`, `obs.graphics`, `obs.media`, `obs.plugins.*`,
  `bloodobs.*`).
- Module map (each `obs/*.blood` file documents its OBS C counterpart in its
  header and in `README.md`): core model `types`, `data`, `properties`,
  `source`, `scene`, `transition`, `filter`, `signal`, `hotkey`, `module`,
  `service`, `context`; media `video`, `graphics`, `audio`, `render`, `io`,
  `encoder`, `media`, `output`; plugins `plugins/sources` and `websocket`
  (OBS WebSocket v5); app `bloodobs/collection`, `bloodobs/demo`,
  `bloodobs/ui`, `app.blood` (CLI entry).
- `README.md` is the user-facing documentation; `blood-lint.json` lists lint
  rules intentionally relaxed for OBS-shaped APIs.
