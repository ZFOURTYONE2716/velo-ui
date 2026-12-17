# ui - Velocode UI

A lightweight immediate-mode UI library for Velocode with its own software 2D
rasterizer. Styling is free-form data: there are no fixed presets, every
`Style` field can be set, and a style stack gives CSS-like inheritance for a
scope. The only pixel-level surface is the `uiCanvas` widget, for image
editors and games.

No dependency beyond the language core: the standard library is not needed.

## Install

`velo.toml`:

```toml
[dependencies]
ui = { github = "ZFOURTYONE2716/velo-ui@master" }
```

`velocode install` fills `.velo/cache`, then `import "pkg:ui"` works.

## Quick start

```velo
import "std:fs"
import "pkg:ui"

var u = uiNew(800, 600, fontOpen(read_bytes("C:\\Windows\\Fonts\\segoeui.ttf"), 12))
uiCardBegin(u, 320, 200)
uiLabel(u, "Hello")
uiHint(u, "dim text")
uiGap(u)
if uiButtonPrimary(u, "Save"):
    println("clicked")
uiButtonFlat(u, "Cancel")
uiCardEnd(u)

var fb = uiRender(u)   // [Int] 0xAARRGGBB, row by row
```

`fontOpen` takes the font file's bytes, so any TrueType font works and the
application owns the file I/O. Glyphs are rasterized on demand at the size
given to `fontOpen` and cached.

## Styling

Every look is a plain combination of data:

```velo
// flat
st.corner = 6
st.bg = fill("#1E293B")
st.border = fill("#475569")
st.borderW = 1

// neumorphism
st.bg = solid(color("#E0E5EC"))
st.sh = dropShadow(color("#A3B1C6AA"), 6, 6, 14)
st.sh2 = dropShadow(color("#FFFFFFBB"), -6, -6, 14)

// glass
st.bg = solid(color("#FFFFFF46"))
st.blur = 12
st.border = solid(color("#FFFFFF78"))

// liquid
st.bg = vgrad(color("#38BDF8AA"), color("#6366F1AA"))
st.corner = 26
```

Colors use the HTML/CSS hex form: `color("#38BDF8")`, `color("#38BDF880")`
(alpha last), `fade(c, 60)` for 60% opacity, and `fill("#38BDF8")` for a solid
`Paint` from hex.

`uiPushStyle(u)` / `uiPopStyle(u)` open a style scope (the stack holds a
copy, so the caller's value is never mutated). `widgetStyleFrom(s)` builds the
normal/hover/press variants a button uses, and `uiButtonWith(u, text, ws)`
takes them explicitly.

## Layout

- Flow layout: a column by default, `uiRowBegin`/`uiRowEnd` for rows,
  `uiRowSized(u, h)` when a row needs a fixed height.
- Widgets size to their content; `w <= 0` stretches to the container.
- `uiAlign(u, 0/1/2)` aligns children: horizontally in a column, vertically
  in a sized row.
- `uiAt(u, x, y)` places the next widget absolutely without consuming flow
  space (overlays, badges).
- `uiSpace(u, h)` / `uiGap(u)` add spacing.

## Widgets

`uiLabel`, `uiLabelStyled`, `uiHint`, `uiBox`, `uiButton`, `uiButtonWith`,
`uiButtonPrimary`, `uiButtonFlat`, `uiCheckbox`, `uiRadio`, `uiSlider`,
`uiProgress`, `uiSelectable`, `uiDivider`, `uiImage`, `uiTooltip`, `uiInput`
(single-line text field), `uiPanelBegin`/`uiPanelEnd`, `uiCardBegin`/
`uiCardEnd`, `uiCanvas`.

## Canvas

`uiCanvas(u, w, h)` (or `uiBackground(u)` for a full-window backdrop) returns a
`Canvas` with `canvasRect`, `canvasPixel`, `canvasFill`, `canvasLine` and
`canvasCircle` - still recorded into the draw list, so clipping, layering and
the glass blur keep working.

## Architecture

- `DrawList` holds neutral commands (rounded rect with paint, text, image,
  clip) in parallel arrays - no struct per command, so a steady UI allocates
  nothing. The UI core never touches the framebuffer, so a GPU backend can
  consume the same list unchanged.
- The software rasterizer draws anti-aliased rounded rects from a signed
  distance field, gradients, soft inner/outer shadows, and backdrop blur for
  glass. `uiRenderInto` reuses a `Raster`, which keeps memory flat across
  frames.

## Window backend

`pkg:ui/win32` (windows_x64) provides `winOpen`, `winPoll` and `winPresent`
around a real Win32 window; `#GUI-APPLICATION` as the first prologue line of
the entry file selects the windows GUI subsystem so no console appears.

```velo
#!/usr/bin/env velocode
#GUI-APPLICATION
import "pkg:ui"
import "pkg:ui/win32"

dfn main() -> Int:
    var win = winOpen(900, 640, "My App")
    var u = uiNew(win.cw, win.ch, fontOpen(read_bytes("C:\\Windows\\Fonts\\segoeui.ttf"), 12))
    var r = rasterNew(u.w, u.h, u.font)
    while winPoll(win) != 0:
        uiFrame(u)
        u.inp.mx = win.mx
        u.inp.my = win.my
        u.inp.click = win.click
        uiPanelBegin(u, 320, 200)
        uiLabel(u, "Hello")
        uiButton(u, "OK")
        uiPanelEnd(u)
        uiRenderInto(u, r)
        winPresent(win, r.fb)
    return 0
```

## License

Not decided yet (pending the project owner).

## GUI programs

Every program that opens a window **must** declare the prologue directive:

```velo
#!/usr/bin/env velocode
#GUI-APPLICATION
```

It selects the Windows GUI subsystem (2) instead of the console one (3), so
no console window appears next to the UI. The directive belongs on line 1
or 2, before any code.

## API summary

Layout and context:

| Call | Purpose |
| --- | --- |
| `uiNew(w, h, font)`, `uiFrame(u)` | context and frame start |
| `uiRowBegin/RowSized/RowEnd` | horizontal flow |
| `uiGridBegin(cols, rows, cellW, cellH)`, `uiGridEnd` | fixed cells |
| `uiPanelBegin/End`, `uiCardBegin/End`, `uiSpace`, `uiGap` | containers and spacing |
| `uiScrollBegin(offset, h)`, `uiScrollEnd` | clipped viewport, returns content height |
| `uiPopupBegin(x, y, w, h)`, `uiPopupEnd` | overlay layer drawn above the page |
| `uiFocusable(rect)`, `uiHot(rect)`, `uiAlloc(w, h)` | focus, hit test, space |
| `uiPushStyle`/`uiPopStyle`, `uiStyle` | style stack |
| `uiTime(u, ms)`, `uiAnimate(u)`, `uiAnimating(u)` | frame clock and animation flag |
| `lerpI`, `easeOut`, `approach` | interpolations |

Widgets: `uiLabel`, `uiLabelWrap`, `uiHint`, `uiButton`, `uiButtonWith`,
`uiButtonSized`, `uiButtonPrimary`, `uiButtonFlat`, `uiCheckbox`, `uiRadio`,
`uiSlider`, `uiProgress`, `uiSelectable`, `uiList`, `uiDropdown`, `uiInput`,
`uiImage`, `uiDivider`, `uiTooltip`, `uiCanvas`, `uiBackground`.

Drawing (raster layer): `dlRect`, `dlText`, `dlTextFont`, `dlClip`,
`dlUnclip`, `rasterNew`, `rasterAddFont`, `rasterRender`, `uiRender`,
`uiRenderInto`, `uiRenderOver`, `fbCopyInto`.

Font metrics (in pixels): `fontAscent`, `fontDescent`, `fontLineHeight` - the
glyph renderer only needs the em box (`font.rows`), but lining text up with a
CSS-like box needs the baseline.

## Performance notes

The rasterizer is software, so the cost is per pixel. Measured on 20 rounded
rects in a 400x300 raster (ms per frame, `bench` style):

| scene | ms |
| --- | --- |
| plain fill | 5 |
| + shadow | 10 |
| + blur | 22 |

What pays off in an app:

- **Cache the static background.** Rasterize the backdrop once into a pixel
  buffer and blit it each frame (`fbCopyInto` + `uiRenderOver`): the demo went
  from ~98% to ~8% of one core.
- **Redraw on change, not every loop.** The Win32 backend reports
  `winDirty`/`winClearDirty` for input, paint and resize, and
  `uiAnimate`/`uiAnimating` covers self-changing frames.
- **Throttle animation to its own step.** A chart that moves every 90 ms does
  not need 60 redraws per second.
- **Reuse contexts.** `uiFrame` rewinds the draw list and the layout stack
  instead of reallocating, and `rasterNew` is only needed on resize.

Known limits: one font per text command unless you register more with
`rasterAddFont`, no text shaping (no kerning or RTL), and no partial redraw
of a frame.
