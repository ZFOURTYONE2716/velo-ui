# ui - Velocode UI

A lightweight immediate-mode UI library for Velocode with its own software 2D
rasterizer. Styling is free-form data: there are no fixed presets, every
`Style` field can be set, and a style stack gives CSS-like inheritance for a
scope. The only pixel-level surface is the `uiCanvas` widget, meant for image
editors and games.

## Install

`velo.toml`:

```toml
[dependencies]
ui = { path = "../ui" }
# or, once published:
# ui = { github = "OWNER/ui@v0.1.0" }
```

## Use

```velo
import "pkg:ui"

var u = uiNew(800, 600, fontOpen("C:\\Windows\\Fonts\\segoeui.ttf", 12))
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

Colors use the HTML/CSS hex form: `color("#38BDF8")`, `color("#38BDF880")`
(alpha last), `fade(c, 60)` for 60% opacity, and `fill("#38BDF8")` for a solid
`Paint` from hex.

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

`uiPushStyle(u)` / `uiPopStyle(u)` open a style scope (the stack holds a
copy, so the caller's value is never mutated).

## Layout

- Flow layout: a column by default, `uiRowBegin`/`uiRowEnd` for rows,
  `uiRowSized(u, h)` when a row needs a fixed height.
- Widgets size to their content; `w <= 0` stretches to the container.
- `uiAlign(u, 0/1/2)` aligns children: horizontally in a column, vertically
  in a sized row.
- `uiAt(u, x, y)` places the next widget absolutely without consuming flow
  space (overlays, badges).
- `uiSpace(u, h)` / `uiGap(u)` add spacing.

## Architecture

- `DrawList` holds neutral commands (rounded rect with paint, text, clip) in
  parallel arrays - no struct per command, so a steady UI allocates nothing.
  The UI core never touches the framebuffer, so a GPU backend can consume the
  same list unchanged.
- The software rasterizer draws anti-aliased rounded rects from a signed
  distance field, gradients, soft inner/outer shadows, and backdrop blur for
  glass. `uiRenderInto` reuses a `Raster`, which keeps memory flat.
- Text is rasterized on demand from a real TrueType file (`fontOpen`), cached
  per glyph: any installed font works at any pixel size.

## Window backend

`pkg:ui/win32` (windows_x64) provides `winOpen`, `winPoll` and `winPresent`.
An app that wants the windows GUI subsystem (no console window) starts its
entry file with `#GUI-APPLICATION`.

## Tests

`tests/ui` (in the main repository) renders every style headlessly to a
framebuffer and prints hashes plus PPM files - no window, no GPU:

```
velocode build tests/ui/src/main.velo -o build/uitest.exe
build/uitest.exe
```

## License

Not decided yet (pending the project owner).
