# BloodOBS

OBS Studio (libobs + built-in plugins + the Studio frontend) implemented in
[Blood](https://github.com/anomalyco/blood). It is a from-scratch port of the
OBS 33.0.1 architecture — sources, scenes, filters, transitions, the audio
mixer, encoders, muxers, outputs, the scene collection/profile store, the
obs-websocket v5 server and a native OBS Studio-style desktop UI — in ~18,000
lines of Blood with 95 tests.

Everything below is implemented in Blood inside this repository: the software
compositor, PNG codec, H.264 encoder, FLV/MP4/MOV/AVI/WAV/Y4M muxers, audio
DSP, WebSocket server and the desktop UI.

![BloodOBS demo scene rendered by the built-in software compositor](docs/demo-main.png)

*The built-in demo collection rendered by `bloodobs render` (the text uses the
built-in 5x7 bitmap font).*

![Intro scene](docs/demo-intro.png)

## Quick start

```sh
# Windows: LLVM/Clang + Blood 0.0.26 on PATH
source ~/.capy/work/blood-env.sh

blood test                                   # 95 tests
blood check                                  # type/ownership/effect check
blood lint                                   # 0 findings
blood build bloodobs.app.main -o bloodobs.exe

./bloodobs.exe doctor                        # self-checks
./bloodobs.exe studio                        # open the OBS-style desktop UI
./bloodobs.exe list                          # modules, sources, filters, outputs...
./bloodobs.exe render --out frame.png        # render the program frame (PNG)
./bloodobs.exe record --format mp4 --duration 2 --out clip.mp4
./bloodobs.exe serve --port 4455 --password secret
```

## Repository layout

| Path | OBS counterpart | Contents |
|---|---|---|
| `obs/types.blood` | `libobs/obs.h`, `obs-defs.h` | Enums (video formats, colorspaces, speaker layouts, blend modes, bounds, patterns, waveforms…), `Vec2`, `TransformInfo`, `Crop`, color helpers |
| `obs/data.blood` | `libobs/obs-data.c` | `Data` ordered settings map (`obs_data_t`) and JSON parser/writer |
| `obs/properties.blood` | `libobs/obs-properties.c` | `Properties` builder (`obs_properties_t`) with bool/int/float/text/color/font/path/list/button items |
| `obs/source.blood` | `libobs/obs-source.c` | Source model: registered types (`SourceRegistry`), per-source settings, audio/volume/balance/sync, filter chain |
| `obs/scene.blood` | `libobs/obs-scene.c` | `Scene`, `SceneItem`, transforms, bounds scaling (inner/outer/to-width/to-height/stretch/max-only), crop-to-bounds, rotation, flips, hit testing |
| `obs/transition.blood` | `libobs/obs-transition.c`, `plugins/obs-transitions` | Cut, Fade, Fade to Color, Swipe, Slide, Stinger, Luma Wipe (procedural built-in wipes + custom luma images) |
| `obs/filter.blood` | `plugins/obs-filters` | 27 filter types: crop/pad, color correction, chroma/color/luma key, scale/aspect, scroll, sharpen, mask, LUT, async delay, gain, noise gate, compressor, limiter, expander, EQ, invert polarity, noise suppression |
| `obs/plugins/sources.blood` | `plugins/image-source`, `plugins/obs-text`, `plugins/win-capture`, `plugins/obs-ffmpeg`, `libobs/obs-slideshow.c` | Source type registry (13 types), OBS defaults, properties, settings application, asset preparation, animation (slideshow, media, test patterns) |
| `obs/video.blood` | `libobs/media-io/video-io.c`, `video-frame.c`, `format-conversion.c` | RGBA8 `Frame`, planar `RawFrame`, RGB↔YUV matrices, I420/NV12/YV12/UYVY/YUY2 conversion, scaling |
| `obs/graphics.blood` | `libobs/graphics` (`graphics.c`, `matrix4.c`, blend ops, effect shaders) | `Mat2D`, OBS blend modes, alpha compositing, transformed sprite drawing with nearest/bilinear sampling, primitives, 5x7 bitmap font |
| `obs/audio.blood` | `libobs/media-io/audio-io.c`, `audio-math.h`, `audio-resampler.c` | Planar f32 `AudioBuffer`, remix, resampling, gain, peak/RMS/dB, tone synthesis (sine/square/triangle/saw/noise), IEC fader curve and OBS dB conversions |
| `obs/render.blood` | `libobs/obs-scene.c` render path, `obs-source.c` video/audio paths | Software pipeline: source content (color, image, text, slideshow, media, test pattern, capture placeholder), scene compositing, filter chains, transition rendering, program/preview frames, audio mixing |
| `obs/encoder.blood` | `plugins/obs-x264`, `plugins/obs-ffmpeg` encoders | H.264 Baseline I_PCM encoder (SPS/PPS, IDR macroblocks, Annex B/AVCC), PCM audio packets, encoder registry |
| `obs/media.blood` | `libobs/media-io` muxers, `plugins/obs-outputs` | WAV encode/decode, AVI writer, FLV muxer, MP4/MOV (ISO BMFF) muxer, Y4M writer, PNG sequence writer |
| `obs/output.blood` | `plugins/obs-outputs` (`flv-mux.c`, `mp4-mux.c`, file output), `obs-ffmpeg` file output | `Recording` output pipeline for mp4/mov/flv/avi/wav/y4m/png/h264/null, program frame+audio push, duration accounting |
| `obs/io.blood` | `libobs/graphics/image-file.c`, `libobs/util` | Image loading (`image` package), own PNG encoder, PNG file save/load, file helpers |
| `obs/signal.blood` | `libobs/obs-signal.c` | Signal hub with connect/disconnect/emit and an event log, `SIGNAL_*` constants |
| `obs/hotkey.blood` | `libobs/obs-hotkey.c` | Hotkey registry, defaults (`OBSBasic.*`, `libobs.*`), per-source hotkeys, key matching |
| `obs/module.blood` | `libobs/obs-module.c` | 11 built-in modules (`obs-filters`, `obs-transitions`, `image-source`, `obs-text`, `obs-ffmpeg`, `obs-x264`, `obs-outputs`, `win-capture`, `rtmp-services`, `obs-websocket`, `bloodobs-core`) with load/unload state |
| `obs/service.blood` | `plugins/rtmp-services` | Service definitions (rtmp_custom, twitch, youtube, facebook), defaults, properties, RTMP URL parsing |
| `obs/context.blood` | `libobs/obs.c` + `UI/window-basic-main` core | `ObsContext`: sources/scenes/transitions, video/audio settings, program/preview/studio mode, active transition, signals, hotkeys, recording/streaming state, `advance()` |
| `obs/websocket.blood` | `plugins/obs-websocket` | OBS WebSocket v5.5.0: HTTP upgrade, RFC 6455 framing, SHA-256 challenge auth, Hello/Identify, 76 requests, events, request batches, loopback TCP server |
| `bloodobs/collection.blood` | `UI/save-load` (scene collections & profiles) | Scene collection and profile JSON persistence (sources, scene items, transforms, filters, audio state, transitions, video/audio settings) |
| `bloodobs/demo.blood` | — | Built-in demo collection (color backdrop, SMPTE bars PiP with bounds scaling, text layers, tone generators, transitions) |
| `bloodobs/ui.blood` | `UI/window-basic-main` + docks | Native Studio UI: menu bar, Scenes/Sources docks, vector preview canvas, transition bar, Studio Mode, recording/streaming controls, Source/Filters/Audio dock, status bar |
| `bloodobs/app.blood` | `UI/obs64` frontend entry | CLI entry (`studio`, `list`, `doctor`, `render`, `record`, `serve`, `init`, `bench`, `help`, `version`) |

## CLI

```
bloodobs [command] [options]

studio, ui     Open the OBS Studio style desktop UI (default)
list           List modules, sources, filters, transitions, encoders, outputs, services
doctor         Self-checks: renderer, PNG, H.264, audio mixer, WAV, collection JSON, WebSocket vectors
render         Render one program frame to PNG
               [--scene NAME] [--width W] [--height H] [--out frame.png] [--collection FILE] [--profile FILE]
record         Record program output
               [--format mp4|mov|flv|avi|wav|y4m|png|h264|null] [--duration SEC] [--fps N]
               [--width W] [--height H] [--out PATH] [--scene NAME] [--transition NAME]
               [--no-audio] [--collection FILE] [--profile FILE]
serve          Run the OBS WebSocket v5 server
               [--port 4455] [--password PW] [--max-connections N] [--collection FILE]
init           Write a demo collection.json and profile.json ([--dir DIR])
bench          Benchmark the software renderer and H.264 encoder ([--frames N] [--width W] [--height H])
```

Output containers produced by `record`:

| Format | Video | Audio | Notes |
|---|---|---|---|
| `mp4` / `mov` | H.264 Baseline I_PCM (AVC1 + avcC) | PCM s16le (`sowt`) | ISO BMFF `ftyp`/`mdat`/`moov` (`isom` / `qt  `) |
| `flv` | H.264 (AVC1 sequence headers + NALU tags) | — | FLV v1, onMetaData, video-only |
| `avi` | 32-bit BGRA DIB frames | PCM s16le | RIFF AVI with `hdrl`/`movi`/`idx1` |
| `wav` | — | PCM s16le | 44-byte RIFF/WAVE header |
| `y4m` | YUV4MPEG2 4:2:0 | — | `YUV4MPEG2 W… H… F… C420jpeg` |
| `png` | PNG sequence (`frame_000001.png`…) | — | directory passed to `--out` |
| `h264` | H.264 Annex B elementary stream | — | SPS + PPS + IDR frames |
| `null` | — | — | discards output |

## Studio UI

`bloodobs studio` (or `bloodobs` with no arguments) opens the native desktop
window built with Blood's `ui` package:

- **Menu bar** — app title, active collection/profile names, *Save Collection*
  (writes `collection.json` + `profile.json`) and *Reload Demo*.
- **Scenes dock** — all scenes with `LIVE`/`PREVIEW` badges, add/remove scene.
  Clicking a scene switches the program (normal mode) or the preview target
  (Studio Mode), using the active transition.
- **Sources dock** — scene items top-to-bottom with visibility toggles,
  selection, and `+Color` / `+Text` / `+Bars` buttons.
- **Preview** — a vector preview canvas of the previewed scene (program scene
  normally, preview scene in Studio Mode, transition target while a transition
  runs). Items are drawn as transformed quads with their source color, image
  average color or text label; the selected item gets an outline. The badge
  reads `PROGRAM` or `PREVIEW`.
- **Transition bar** — one button per transition (active one highlighted), a
  duration slider (50–3000 ms), a Studio Mode switch and a *Transition* button
  (also bound to `Space`).
- **Controls** — *Start/Stop Recording* (records the program output to
  `recordings/bloodobs_NNN.mp4` using the software renderer; existing files are
  never overwritten), *Start/Stop
  Streaming* (output state; see limitations) and live timers.
- **Right dock** — *Source* tab (name, kind, dimensions, position/scale/
  rotation sliders, crop, blend mode, visibility/lock switches, move up/down,
  remove), *Filters* tab (toggle/remove filters, add Crop, Color, Chroma,
  Sharpen, Gain) and *Audio* tab (mute and volume slider for every audio
  source).
- **Status bar** — status messages plus resolution, FPS, sample rate and
  source/scene counts.

A 33 ms tick advances transitions, timers and recording.

## WebSocket API

`bloodobs serve` runs the OBS WebSocket v5.5.0 server (RPC v1) directly over
`std.sys.Net` on `127.0.0.1`:

- HTTP upgrade with `Sec-WebSocket-Accept = base64(SHA-1(key + GUID))`.
- Hello with `obsWebSocketVersion: "5.5.0"`, `rpcVersion: 1` and, when a
  password is set, `authentication: { challenge, salt }`; Identify validates
  `base64(sha256(base64(sha256(password + salt)) + challenge))`.
- RFC 6455 text/binary/continuation frames, ping/pong, close codes (4009 on
  auth failure), 16-bit and 64-bit lengths.
- Request/response (`op 6/7`), request batches (`op 8/9`), events (`op 5`) and
  `BroadcastCustomEvent`.
- 76 requests: `GetVersion`, `GetStats`, hotkeys, video settings, scene list/
  program/preview scenes, scene CRUD and rename, scene items (list, id, index,
  enabled, locked, blend mode, transform get/set, create, remove), inputs
  (list, kinds, settings, rename, mute, volume, balance, sync offset, monitor
  type), `GetSourceActive`, `GetSourceScreenshot` (PNG data URL, optional
  resize), filters (list, get, create, remove, enable, settings), transitions
  (kinds, list, current, select, duration, studio trigger, T-bar), Studio Mode,
  record/stream status and start/stop/toggle, outputs, profile/scene collection
  lists and `GetSpecialInputs`.
- Events mapped from the internal signal hub: program/preview scene changes,
  scene item enable/lock/created/removed/selected/deselected/reindexed, input
  mute/volume/created, filter enable, transition start/end, studio mode, record
  and stream state, scene list changes.
- `serve` ticks the context in real time while a client is connected, so
  transitions advance and `StartRecord`/`StopRecord` capture real MP4 files
  under the next unused `recordings/bloodobs_NNN.mp4` (returned as
  `outputPath`); recordings are finalized on stop or when the client
  disconnects. Hotkey
  requests execute the bound OBS actions, request batches honor
  `haltOnFailure`, and `Reidentify` requires an already-authenticated session.

An end-to-end check with a real WebSocket client against `bloodobs.exe serve`
covers authentication, requests, events, screenshots and filters.

## Scene collections and profiles

`bloodobs init` (and *Save Collection* in the UI) writes OBS-shaped JSON:

- `collection.json` (`format: "bloodobs.scene_collection/1"`) — `name`,
  `currentScene`/`currentProgramScene`/`currentPreviewScene`, `studioMode`,
  `video`, `audio`, `currentTransition`, `transitions` (name, id, settings) and
  `sources`. Every source carries `id` (kind), `uuid`, `settings`, audio state
  (`muted`, `volumeDb`, `balance`, `syncOffsetMs`, `monitorType`), its `filters`
  and, for scenes/groups, `items` with source name, visibility, lock, position,
  scale, rotation, alignment, bounds, crop, blend type, scale filter and
  transition flag.
- `profile.json` (`format: "bloodobs.profile/1"`) — `name`, `video` (base and
  output size, FPS, pixel format, colorspace, range, scale type) and `audio`
  (sample rate, channels).

Loading resolves items and filters by name in a second pass, rebuilds ids and
reloads assets (images, media, stinger frames, wipes).

## Building and testing

- Toolchain: Blood 0.0.26, LLVM/Clang 21.1.8 (see `AGENTS.md`). Dependencies in
  `package.blood`: `image`, `color`, `math`, `ui`, `ui.app` (all `.Blood`,
  pinned in `package.lock`).
- `blood test` — 95 tests across all modules (compositor math, codecs, muxers,
  JSON, collections, WebSocket, UI state and headless layout).
- `blood check`, `blood lint` — clean (see `blood-lint.json` for the rules
  intentionally relaxed: public API surface only exercised by tests, a few
  per-iteration event clones, OBS-shaped parameter lists).

## Honest scope

BloodOBS is a working, tested port of the OBS architecture, but it is a
software reimplementation, not a binary-compatible plugin host:

- **Renderer** — CPU software compositor writing RGBA8 frames. It is not
  real-time at HD resolutions (`bloodobs bench` reports live numbers; the
  scene renders at base canvas size and is then scaled to output size).
- **H.264 encoder** — Baseline profile using only `I_PCM` macroblocks: valid,
  decodable H.264 with tiny CPU cost but very large bitrate. No CABAC, motion
  estimation or other profiles. No AAC encoder: MP4/MOV/AVI carry PCM audio,
  FLV is video-only. MP4/MOV recordings stream each encoded sample to disk as
  it is captured and append the `moov` index on stop, so memory stays flat
  during recording (other containers still buffer in memory).
- **Capture** — Display/Window/Game capture render labelled placeholder frames
  (no OS screen/window capture APIs). Media sources decode WAV audio, image
  sequences and single images (no FFmpeg demuxing/decoding of arbitrary video
  files). Slideshows load image files from a directory.
- **Text** — rendered with the built-in 5x7 bitmap font, not GDI+/FreeType.
- **Streaming** — service definitions and RTMP URL parsing exist, but there is
  no RTMP/TLS network transport; `StartStream`/the UI toggle output state only.
- **Modules** — the 11 modules are built into the binary; there is no dynamic
  plugin loading (`.dll`/`.so`).
- **WebSocket** — `ws://` only (no TLS), one connection handled at a time by
  `serve`, and only the requests/events listed above.
- **UI** — the preview is a vector schematic of scene geometry/colors/text
  labels rather than the final composited pixels; the full software renderer
  is used for screenshots, CLI rendering and recording.

## OBS reference

Ported against OBS Studio `33.0.1-104-g1aa92f240` (`Q:\obs-studio` on the
development machine): `libobs/obs-*.c`, `libobs/media-io/*`, `libobs/graphics/*`,
`plugins/obs-filters/*`, `plugins/obs-transitions/*`, `plugins/image-source/*`,
`plugins/obs-text/gdiplus/*`, `plugins/obs-ffmpeg/*`, `plugins/obs-x264/*`,
`plugins/obs-outputs/*`, `plugins/win-capture/*`, `plugins/rtmp-services/*` and
`plugins/obs-websocket/*`.
