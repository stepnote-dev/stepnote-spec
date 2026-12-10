# Changelog

All notable changes to the Stepnote specification are recorded here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the
specification is versioned with [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed
- `pos=` was a display label; it is now a change of position that stays in effect. The
  reserved `hold:` header becomes a deprecated alias of `pos:`.

### Added
- Holds and arms (§11.5): `pos:`, `hands:` and `arms:` headers give the starting hold;
  `pos=`, `hands=` and `arms=` on a step mark a change that lasts until the next one. The
  derived model carries each step's frame and what it changes.
- The `hold` drawing layer (§16.4) and diagnostic `SN019` (unknown hold or arm value).
- `pattern` block kind (previously reserved): figure links, steps and panels joined into one
  figure; patterns may nest and routines may link them (§14.5).
- Link targets `[[Note#Heading]]`, `[[Note#Outer#Heading]]`, `[[#Heading]]`,
  `[[Folder/Note]]`, `[[Note#^id]]`, and `|display` text (§14.4).
- Diagnostics `SN088` (link matches several blocks) and `SN089` (link loops back).
- AST: figure links carry `at`, the number of lead steps written before them.

## [0.2.0] - 2026-12-09

### Added
- Angle directions, body-relative and clockwise: `45deg`, `-90°`, `45R`, `1/8L` (§7.2).
- Step size words `zero`, `tiny`, `small`, `half`, `three-quarter`, `full`, `long`,
  `reaching`, `extended`; `size=` modifier; `size:` header; per-dance default size (§8).
- More direction aliases: `diag-fwd`, `df`, `diag-back`, `db`, `cross`, `backward`.
- Rendering hints `layout:` (`progression`, `panels`, `in-place`), `partner:`, `show:`, and the layer hints `draw:` and `hide:` (§16).
- Weight point (`wx`, `wy`) per step and the `weight` drawing layer (§15.2, §16.4).
- `turn=90deg` form and the `pivot` flag.
- Dances: bolero, mambo, West Coast Swing, bachata, hustle, country two step, line.
- `x-` extension keys, `stepnote:` version header.
- Diagnostics `SN017`, `SN018`, `SN022`.
- JSON Schemas for the AST and derived model; conformance suite.

### Changed
- Landing positions are defined from a single close point (§15.2). Named directions at
  full size give the same positions as 0.1; `side` now scales from the close point.
- Latin and social dances default to `half` size (0.1 used `full` for every dance).
- The specification is now a Markdown document with BCP 14 conformance language.

## [0.1.0] - 2026-12-06

### Added
- First draft: figures, routines, counts, turns, alignment, footwork contacts, partnership,
  panels, diagnostics, reference engine.
