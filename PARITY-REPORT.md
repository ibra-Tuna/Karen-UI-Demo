# Karen HTML ↔ Penpot parity report

Generated from live Penpot (`karen-desktop-ui`) exports vs headless-Chrome captures of
`karen-demo/index.html`, 111 boards × 4 breakpoints.

## Method

- Penpot boards exported server-side through the MCP `export_shape` tool (raw JSON-RPC,
  `format: png`, `mode: shape`) and written straight to disk, so no model/image step is involved.
- HTML captured at native 100 % zoom (frame element exactly `board.w × board.h`) with
  `--disable-lcd-text` to remove Chromium subpixel antialiasing.
- Compared with `pixelmatch` (threshold 0.1, AA excluded) and an ink-mask IoU check.

## Board inventory

| Page | Boards |
|---|---|
| 00 Foundations | 13 |
| 01 Components | 36 |
| 02 App Shell | 3 |
| 03 Chat | 14 |
| 04 Drawers | 8 |
| 05 Settings | 8 |
| 06 Responsive | 4 |
| 07 Prototype | 14 |
| 08 Motion | 11 |
| **Total** | **111** |

Live Penpot reports the same 111 boards, same page split, no duplicate board names.
`karen-demo/boards/*.js` also contains 111 board packs.

## Shape-layer parity (authoritative)

Rendered HTML with text shapes hidden vs Penpot export (which also has no glyphs on those
boards). 111/111 boards compared, identical dimensions.

| Metric | threshold 0.1 | threshold 0.25 | threshold 0.4 |
|---|---|---|---|
| mean mismatch | 0.82 % | **0.18 %** | 0.15 % |
| p50 | 0.73 % | 0.13 % | 0.11 % |
| max | 1.98 % | 0.95 % | 0.78 % |

At a perceptual threshold, **99.8 % of pixels are identical**; the residual is 1 px border
antialiasing (e.g. `Type scale` differs on 2 057 px, all on the board border).

## Text parity: not measurable from Penpot exports

Penpot's MCP export pipeline cannot rasterize text shapes:

```
export_shape("Type scale / Title"  text shape)  -> 480x32 PNG, 0.0 % opaque pixels
export_shape("Type scale / Sample body"         -> 320x43 PNG, 0.0 % opaque pixels
export_shape("Type scale"  board)               -> 520x500 PNG, 0 bright pixels
HTML capture of same board                      -> 8 078 bright pixels
```

Text is therefore absent from many board exports and substituted/offset in others, which is
why the with-text diff (mean 2.17 %, p50 2.01 %) is *higher* than the textless diff.

Text fidelity is instead established by construction and DOM audit:

- board HTML/CSS is Penpot's own `generateMarkup` / `generateStyle` output, unmodified except
  for the documented `line-height > 3 → px` normalisation;
- 444/444 DOM checks pass (text count, fonts, bounds, clipping, text-text overlap).

## Structural / legibility audit — 444 checks, 0 failures

111 boards × {1440×900, 1280×800, 1024×700, 700×900}; per check:

- board view active, exactly one `.frame`, frame size == board size (±1 px)
- rendered text-shape count == pack text count
- only `Inter` and `Google Sans Code`
- no text outside the frame, no clipped text, no text-text overlap

```
audited 1440x900 fails 0
audited 1280x800 fails 0
audited 1024x700 fails 0
audited 700x900  fails 0
TOTAL {"checks":444,"failures":0}
```

## Static verification

`node --check karen-demo/app.js` → PASS

`karen-demo-verify.js` →

```json
{"colors":{"hexColors":25,"nonNeutralHex":[],"rgbTriples":14,"nonNeutralRgb":[],"gradients":0},
 "pass":true}
```

## Known intentional difference

`02 App Shell` `BottomTerminal` label overlaps the terminal rule in the Penpot source. The
renderer moves that one label (`karen-demo/app.js`, `applyBoardFixups`) to
`max(0, h - 125)px` with `20px` height. This is the only deliberate HTML-side deviation.

## Artifacts

```
C:\Users\Ibra\AppData\Local\Temp\opencode\karen-visual\
  boards.json                 111 boards (page, name, id, w, h)
  penpot-shape\               111 Penpot PNGs (server-rendered)
  html\native2\               111 HTML captures with text, 100 %
  html\notext2\               111 HTML captures with text shapes hidden
  diff-notext2\               per-board diff images
  diff-shape-layers.json      shape-layer summary + per-board ratios
  diff-native2-summary.json   with-text summary
  audit-444.json              structural audit results
```
