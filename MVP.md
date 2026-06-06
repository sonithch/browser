# Browser from Scratch — MVP

## Goal
Build a minimal browser in Rust using `winit` for windowing. Learn browser internals by building each layer from scratch, expanding iteratively.

## Tech Stack
- **Language**: Rust
- **Window**: `winit` — cross-platform window + event loop
- **Pixels**: `softbuffer` — CPU pixel buffer (no GPU required for MVP)
- **Fonts**: `fontdue` — pure-Rust font rasterizer

## Project Structure
```
browser/
├── Cargo.toml
├── src/
│   ├── main.rs           # winit event loop, window setup
│   ├── html/
│   │   ├── mod.rs
│   │   ├── lexer.rs      # tokenize HTML into tags/text
│   │   └── parser.rs     # build DOM tree from tokens
│   ├── dom/
│   │   └── mod.rs        # Node, Element, Text types
│   ├── css/
│   │   ├── mod.rs
│   │   ├── lexer.rs      # tokenize CSS
│   │   └── parser.rs     # parse rules, selectors, declarations
│   ├── style/
│   │   └── mod.rs        # apply CSS rules to DOM → styled tree
│   ├── layout/
│   │   └── mod.rs        # box model, block layout, compute rects
│   └── render/
│       └── mod.rs        # walk layout tree → draw calls (pixels)
```

## Build Order

| Step | Module | What it does |
|------|--------|--------------|
| 1 | `main.rs` | Open a winit window, fill solid color, run event loop |
| 2 | `dom` | Define `Node` enum (Element, Text) |
| 3 | `html/lexer` | Scan bytes → tokens (OpenTag, CloseTag, Text) |
| 4 | `html/parser` | Token stream → DOM tree |
| 5 | `css/lexer + parser` | Parse `selector { prop: value; }` → `Rule` structs |
| 6 | `style` | Match CSS rules to DOM nodes |
| 7 | `layout` | Compute `x, y, width, height` for each node (block model) |
| 8 | `render` | Draw rectangles + rasterized text to pixel buffer |
| 9 | Wire-up | Parse hard-coded HTML/CSS → render to window |

## MVP Success Criteria
Render a window displaying:
```html
<html>
  <body style="background: #fff;">
    <h1>Hello, Browser!</h1>
    <p>This is my browser.</p>
  </body>
</html>
```
- Background color applied from CSS
- Text rendered at correct positions
- Block elements stack vertically

## Future Phases
- **Phase 2**: File/URL loading, address bar, navigation
- **Phase 3**: Inline layout, flexbox
- **Phase 4**: JavaScript (via `quickjs-rs`)
- **Phase 5**: HTTP networking (via `reqwest`)
