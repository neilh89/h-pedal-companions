# Boss Pedal Web MIDI Editors

Free, browser-based editors for classic Boss/Roland pedals. Each editor is a single
self-contained HTML file that talks to the pedal over **Web MIDI (Roland SysEx)** —
no install, no build, no account, and nothing leaves your machine.

| Editor | Pedal | File |
|---|---|---|
| RV-500 | Boss RV-500 reverb (12 modes) | `rv500-editor.html` |
| SDE-3000EVH | Boss SDE-3000EVH dual delay | `sde3000evh-editor.html` (generated) |
| SDE-3000D | Boss SDE-3000D dual delay | `sde3000d-editor.html` (generated) |

`index.html` is a landing page linking all three.

## Using the editors

**Requirements:** Chrome or Edge (desktop, or Chrome on Android) — Safari and Firefox
don't support Web MIDI. A USB connection to the pedal.

- **Hosted:** open the page, click **Connect**, allow MIDI access, **Identify**, **Read patch**.
- **Local:** Web MIDI needs a secure context, so serve the folder rather than double-clicking
  the file: `python -m http.server` → `http://localhost:8000`.

Every editor has: read/write of the live patch, a **pedal memory navigator** (recall via
Bank Select + Program Change, write with read-back verification), one-click preset
libraries, **My Patches** (browser-local saves), **Share link** (a URL that encodes the
whole patch), JSON save/load, **.syx export**, A/B compare, undo, a MIDI monitor showing
every byte, and plain-language help on each control.

## Accuracy

All SysEx addresses, encodings and value tables are verified against the official Roland
MIDI Implementation documents (included in this repo as PDFs), not guessed. Presets are
labeled honestly: factory data where it exists (e.g. the complete SRV-2000 factory library,
transcribed from the 1985 owner's manual), "≈ approx" where values are interpretations.

Known assumption not yet verified on hardware: the SDE editors assume the pedal's default
PC MAP is sequential (memory 1 = PC 1 … memory 100 = PC 100) for recall, and that the
pedals accept SysEx writes to stored-memory addresses. If your unit behaves differently,
the front-panel WRITE workflow still applies (dial the sound in, then long-press the bank
button on the pedal).

## Development

The two SDE editors are **generated from one shared source** so a fix lands in both:

```
src/sde-core.html   ← edit THIS (markup + CSS + JS, device-agnostic)
build.py            ← per-device profiles (model ID, SYSTEM offsets, banks, theme)
                       injected at the __DEVICE_CONFIG__ token
```

```sh
python build.py     # or: uv run python build.py
# → writes sde3000evh-editor.html and sde3000d-editor.html
```

Never hand-edit the generated files — the next build overwrites them.
`rv500-editor.html` is standalone (edit directly).

## Disclaimer

Unofficial hobby project, not affiliated with Boss/Roland. Writing to pedal memory
overwrites that memory slot — back up your patches (Save file / .syx) first.
