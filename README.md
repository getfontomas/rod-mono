# Rod Mono

**Rod Mono** is a free, open-source modular geometric monospace typeface inspired by ancient Chinese counting rods (*suanchou* / 算筹), designed by [Fontomas](https://getfontomas.com).

![Rod Mono Showcase](specimens/rod-mono-showcase.png)

## Design Grammar

Every glyph in Rod Mono follows one strict **Pure Physical Counting-Rod Standard**:

- **Unclipped 90-degree rectangular rods**: Every stroke is an integer-aligned rectangular rod (`64u` uppercase / `60u` lowercase) on a **600-unit fixed pitch** (`CAP 720`, `xHeight 500`) — zero sheared miter cuts and zero pixel staircases.
- **Zero-weld physical clearance**: Intersecting and corner strokes never fuse together, maintaining deliberate abutment gaps (`>= 18u` on primary letters/digits, `>= 14u` on dense symbols and diacritics).
- **Spine vs. notched-corner grammar**: Straight-spined glyphs (`B D E F H K L M N P R W 5`) keep continuous vertical stems, while curved/looped forms (`C G J O S U 0 6 8 9`) share four-corner notched frames.

![Rod Mono Specimen Overview](specimens/RodMono-overview.png)

## OpenType & Character Set

| Feature / Block | Details |
| --- | --- |
| **Glyph count** | 326 glyphs (600u fixed pitch across all glyphs) |
| **Latin coverage** | Full ASCII, code punctuation, math & currency symbols, arrows, and Pan-European diacritics |
| **`ss01` (Counting Rod Numerals)** | Contextually converts standard ASCII `0–9` (up to 12 places) into alternating vertical (*zongshi*) and horizontal (*hengshi*) positional counting rods (units vertical, tens horizontal, hundreds vertical, etc.) |
| **`ss02` (Plain Zero)** | Switches the default slashed zero (`0`) to an open rectangular frame (`zero.plain`) |
| **Unicode block** | Counting Rod Numerals `U+1D360`–`U+1D371` (`1–9` vertical and horizontal) |

## Download & Installation

Grab the latest packaged release archive (`RodMono-v1.000.zip`) from [GitHub Releases](https://github.com/getfontomas/rod-mono/releases/tag/v1.0.0), or clone this repository.

### Desktop
Install either `fonts/otf/RodMono-Regular.otf` (`psautohint`) or `fonts/ttf/RodMono-Regular.ttf` (`ttfautohint`).

### Web (`@font-face`)

Copy `fonts/webfonts/RodMono-Regular.woff2`, `RodMono-Regular.woff`, and `rod-mono.css`, or embed directly:

```css
@font-face {
  font-family: "Rod Mono";
  src:
    url("RodMono-Regular.woff2") format("woff2"),
    url("RodMono-Regular.woff") format("woff");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

.counting-rods {
  font-family: "Rod Mono", monospace;
  font-variant-numeric: tabular-nums;
  font-feature-settings: "ss01" 1;
}

.plain-zero {
  font-family: "Rod Mono", monospace;
  font-feature-settings: "ss02" 1;
}
```

## Repository Contents

- `fonts/otf/` — Autohinted OpenType/CFF desktop font (`RodMono-Regular.otf`)
- `fonts/ttf/` — Autohinted TrueType desktop font (`RodMono-Regular.ttf`)
- `fonts/webfonts/` — Hinted `WOFF2` / `WOFF` webfonts + stylesheet (`rod-mono.css`)
- `sources/` — Normalized UFO3 source (`RodMono-Regular.ufo`), Glyphs 4 source (`RodMono.glyphs`), OpenType feature code (`features.fea`), and family spec (`family.yaml`)
- `specimens/` — Rendered specimen sheets and showcase graphics

## License

Released under the [SIL Open Font License 1.1](LICENSE). Free for personal, academic, open-source, and commercial use.

Designed and published by [Fontomas](https://getfontomas.com) (`juve@getfontomas.com`).
