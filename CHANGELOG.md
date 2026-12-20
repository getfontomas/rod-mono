# Changelog

## v1.0.0 — 2026-12-21

Initial open-source release under the SIL Open Font License 1.1.

### Highlights
- **Pure Physical Counting-Rod Standard**: Every stroke is an unclipped 90-degree rectangular rod (`Rod`) on a strict `600u` fixed monospace pitch (`CAP = 720`, `XH = 500`, `T = 64` uppercase / `60` lowercase), with `>= 18u` clearance on primary letters and digits (`>= 14u` on dense symbols and diacritics) and zero welded intersections.
- **326 Glyphs / Pan-European Latin**: Full ASCII uppercase, lowercase, figures, code punctuation, math operators, currency symbols, arrows, European special letters (`Æ Œ Ø Ð Þ ß Ł`), and accented Latin composites.
- **Unicode Counting Rod Numerals (`U+1D360`–`U+1D371`)**: Complete vertical (*zongshi*) and horizontal (*hengshi*) counting-rod digits `1–9`, plus positional zero frames (`rod.zero`, `rod.zero.h`).
- **OpenType Features**:
  - `ss01` (*Counting Rod Numerals*): Contextual right-to-left positional substitution converting ASCII digits `0–9` (up to 12 places) into alternating vertical/horizontal counting rods.
  - `ss02` (*Plain Zero*): Open rectangular zero alternate (`zero.plain`) without slash.
- **Production Hinting & Packaging**:
  - TrueType hinting via `ttfautohint` (with `head.flags` bit 3 set) synced to `WOFF` and `WOFF2`.
  - CFF PostScript hinting via `psautohint` for `.otf`.
  - Verified clean across automated geometry/collision/shaping checks and FontBakery (`0 FAIL`, `0 FATAL`).
