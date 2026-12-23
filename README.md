# spritesheetgen-sheet-inspector

A self-contained **sprite sheet grid inspector in vanilla Canvas 2D**. Drop a sprite-sheet PNG (or pick a file), get the uniform cell grid detected from transparent seams, inspect every frame with index, x/y offset, size and bounding box, see a list of problems, and export the frame table as TexturePacker-style JSON (`frames` array). A procedurally drawn 4×2 sample sheet loads at start-up, so the page works without any file.

**Live demo (GitHub Pages):** https://terror668.github.io/spritesheetgen-sheet-inspector/

## What it does

- **Grid detection**: reads the alpha channel once, marks every fully transparent row and column, and derives the cell width × height from the stride between occupied bands.
- **Override**: type your own cell width, height and frame count at any time.
- **Frame table**: index, `x` / `y` offset, `w` × `h`, tight alpha bounding box per frame, and a thumbnail.
- **Checks**: sheet not divisible by the cell, transparent outer rows/columns (1 px padding or spacing), non power-of-two sheet, sheet over 4096 or 8192 px, frames with empty alpha.
- **Export**: TexturePacker-style JSON with `frame`, `rotated`, `trimmed`, `spriteSourceSize` and `sourceSize` per frame; `meta.image`, `meta.size`.

One HTML file, no build step, no dependencies, no network requests. Everything runs locally in the browser; nothing is uploaded.

## Limits

Detection assumes a single uniform grid. Trimmed, irregularly packed or rotated sheets need a manual cell size, or a tool that slices each frame on its own.

## Related tools

I'm Terry Long, the author of this page, and I also build SpriteSheetGen:

- [Sprite sheet cutter](https://spritesheetgen.com/sprite-sheet-cutter/) — split a sheet into individual PNG frames, with grid detection, trim and re-align
- [Sprite sheet maker](https://spritesheetgen.com/sprite-sheet-maker/) — pack loose frames into a sheet
- [Godot 4 sprite sheet workflow guide](https://spritesheetgen.com/guides/godot-4-sprite-sheet-workflow/) — engine-side notes for `AnimatedSprite2D`

## License

MIT
