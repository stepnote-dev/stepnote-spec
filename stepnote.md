# Stepnote Specification

**Version:** 0.2.0 (Draft)
**Date:** 2026-12-09
**Status:** Working draft. Breaking changes are possible until 1.0.0.
**Editors:** Stepnote contributors
**Media type (proposed):** `text/x-stepnote`
**File extension:** `.stepnote`
**Markdown fence info string:** `stepnote`
**License:** [AGPL-3.0-only](LICENSE)

---

## Abstract

Stepnote is a plain-text notation for partner-dance and solo footwork. One block of text
describes one *figure*: which foot moves, in which direction, how far, on which count, with
which turn and foot contact. A *routine* block chains figures around a room. The notation is
written for people first: a step is one line that can be typed from memory in a studio.
This document defines the syntax, the meaning of every construct, the geometry a renderer
must derive from it, and the diagnostics a conforming processor reports.

## Status of this document

This is a draft. Features are marked with a stability label:

| Label | Meaning |
|---|---|
| **stable** | Will not change in a breaking way before 1.0.0 without a deprecation cycle. |
| **draft** | Specified and implemented by the reference implementation; may change. |
| **reserved** | Syntax is reserved; processors must not assign it another meaning. |

Changes are proposed through the process in [CONTRIBUTING.md](CONTRIBUTING.md) and recorded
in [CHANGELOG.md](CHANGELOG.md).

## Table of contents

1. [Conformance](#1-conformance)
2. [Terminology](#2-terminology)
3. [Document model](#3-document-model)
4. [Lexical structure](#4-lexical-structure)
5. [Header fields](#5-header-fields)
6. [Steps](#6-steps)
7. [Directions](#7-directions)
8. [Step size (distance)](#8-step-size-distance)
9. [Timing and counts](#9-timing-and-counts)
10. [Turns and alignment](#10-turns-and-alignment)
11. [Footwork and body labels](#11-footwork-and-body-labels)
12. [Partnership](#12-partnership)
13. [Panels](#13-panels)
14. [Routines](#14-routines)
15. [Geometry model](#15-geometry-model)
16. [Rendering hints](#16-rendering-hints)
17. [Diagnostics](#17-diagnostics)
18. [Defaults](#18-defaults)
19. [Grammar](#19-grammar)
20. [Processing model (normative summary)](#20-processing-model)
21. [Security and privacy considerations](#21-security-and-privacy-considerations)
22. [Versioning and extensibility](#22-versioning-and-extensibility)
- [Appendix A: Examples](#appendix-a-examples)
- [Appendix B: Changes from 0.1](#appendix-b-changes-from-01)

---

## 1. Conformance

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**,
**SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be
interpreted as described in [BCP 14](https://www.rfc-editor.org/info/bcp14)
([RFC 2119], [RFC 8174]) when, and only when, they appear in all capitals.

Sections marked *(non-normative)*, examples, and notes are informative.

There are three conformance classes:

- **Document.** A Stepnote document conforms if it matches the grammar in [§19](#19-grammar)
  and produces no diagnostic of level `error` when processed.
- **Parser.** A conforming parser MUST accept every conforming document, MUST produce the
  abstract syntax tree (AST) described by [`schema/ast.schema.json`](schema/ast.schema.json),
  and MUST report the diagnostics of [§17](#17-diagnostics) with the stated codes and levels.
  A parser MUST NOT throw or abort on any input; malformed lines produce diagnostics.
- **Renderer.** A conforming renderer MUST derive step timing ([§9](#9-timing-and-counts))
  and positions ([§15](#15-geometry-model)) as specified, within a tolerance of 0.001 stride
  and 0.01 beat. Visual styling is not constrained.

The [conformance suite](conformance/) contains input documents and the expected AST and
derived model for each. A processor claiming conformance SHOULD pass it.

## 2. Terminology

- **Figure.** A named, ordered list of steps danced as a unit.
- **Step.** One movement of one foot, with or without a transfer of weight.
- **Lead / follow.** The two roles of a couple. Figures are written from the lead's side.
- **Standing foot.** The foot carrying the dancer's weight before a step.
- **Moving foot.** The foot named on the step line.
- **Stride.** The unit of distance. 1 stride is one normal walking step,
  0.65 m by default ([§18](#18-defaults)).
- **Facing.** The direction the dancer's body faces, in degrees clockwise.
- **Line of dance (LOD).** The direction of travel around the room, counter-clockwise seen
  from above, with the wall on the dancer's right.
- **Beat.** One count of music. Durations are measured in beats.
- **Processor.** Software that reads Stepnote: a parser, a renderer, or both.

## 3. Document model

### 3.1 Blocks

A Stepnote *block* is the text of one figure or routine. In Markdown it is a fenced code
block whose info string is `stepnote`:

````markdown
```stepnote
figure: Waltz box
dance: waltz
1 LF fwd   1
2 RF side  2
3 LF close 3
```
````

A standalone file with the extension `.stepnote` contains exactly one block.

A block has a **header** of `key: value` lines, an optional **separator** line `---`, and a
**body**. The header ends at the separator or at the first body line, whichever comes first.

### 3.2 Block kinds

| Kind | Chosen when | Body holds | Stability |
|---|---|---|---|
| `figure` | Default | Step lines, panel markers, an optional `=== follow` section | stable |
| `pattern` | A `pattern:` header is present | Figure links, step lines, panel markers, an optional `=== follow` section, in any order | draft |
| `routine` | A `routine:` header is present, or the body contains a figure link `[[...]]` and there is no `pattern:` header | Figure links | draft |

### 3.3 Embedding in a note *(non-normative)*

A figure note pairs searchable front matter with one Stepnote fence. Recommended front matter:
`type: figure`, `dance`, `level`, `timing`, `enter`, `exit`, `aliases`, `follows`, `leads-to`.
Patterns and routines link to figures by name, note title, or alias using `[[Name]]`, and to
one block of a note with several using `[[Note#Heading]]` ([§14.4](#144-link-targets)).

## 4. Lexical structure

| Topic | Rule |
|---|---|
| Encoding | UTF-8. Lines end with LF or CRLF. A leading byte order mark MUST be ignored. |
| Whitespace | Space (U+0020) and tab (U+0009) separate tokens. Leading and trailing whitespace on a line is ignored. |
| Blank lines | Ignored everywhere. |
| Comments | `#` at the start of a line, or preceded by whitespace, starts a comment that runs to the end of the line. A `#` inside double quotes is text. |
| Case | Feet, directions, size words, flags, alignments, footwork, and modifier keys are case-insensitive. Header keys are case-insensitive; header values keep their case. |
| Numbers | Decimal with `.` as the separator and a leading digit: `1`, `0.5` (not `.5`). No thousands separators. |
| Quoted text | Double quotes protect whitespace and `#`: `note="reach, then rise"`. There are no escape sequences. |
| Tokens | A step line is split at unquoted whitespace. |

## 5. Header fields

A header line has the form `key: value`. Keys are made of letters, digits, and `-`, starting
with a letter. A header line after the body has started is an error (`SN021`). An unknown key
is kept in the AST `meta` map and produces warning `SN020`.

| Key | Applies to | Value | Default | Stability |
|---|---|---|---|---|
| `figure` | figure | Display name | `Untitled` | stable |
| `title` | figure | Display name if `figure` is absent | — | stable |
| `routine` | routine | Display name; its presence makes the block a routine | — | draft |
| `pattern` | pattern | Display name; its presence makes the block a pattern ([§14.5](#145-patterns)) | — | draft |
| `dance` | both | A dance key from [§18.1](#181-dances). Spaces and `_` normalise to `-`. | none (`SN041`) | stable |
| `timing` | figure | Free-text rhythm label, such as `SSQQS`. Display only. | — | stable |
| `meter` | both | Beats per bar, a positive integer | from `dance`, else 4 | stable |
| `tempo` | both | `120`, `120 bpm`, or `30 bars` (bars per minute) | from `dance`, else 100 | stable |
| `size` | figure | Default step size ([§8](#8-step-size-distance)) for steps that give none | from the dance family | draft |
| `enter` | figure | Alignment faced at the start ([§10.2](#102-alignment)) | `LOD` | stable |
| `exit` | figure | Alignment expected at the end; checked (`SN072`) | not checked | stable |
| `weight` | figure | `LF` or `RF`: the standing foot at the start | opposite of the first moving foot | stable |
| `footwork` | both | `natural` or `off` ([§11.3](#113-natural-defaults)) | `natural` | draft |
| `room` | routine | `WxD` in metres, e.g. `14x9` | `14x9` (`SN080`) | draft |
| `stride` | routine | Metres per stride | `0.65` | draft |
| `start` | routine | `x,y ALIGN`: metres from the bottom-left corner, then an alignment | `1,1 LOD` (`SN081`) | draft |
| `layout` | figure | Rendering hint ([§16](#16-rendering-hints)) | renderer setting | draft |
| `partner` | figure | Rendering hint: `none`, `follow`, `split`, `overlay` | renderer setting | draft |
| `show` | both | Rendering hint: comma list of `figure`, `timeline`, `table`, `diag` | renderer setting | draft |
| `draw` | figure | Rendering hint: the exact layers to draw ([§16.4](#164-layers-draw-and-hide)) | renderer setting | draft |
| `hide` | figure | Rendering hint: layers to leave out ([§16.4](#164-layers-draw-and-hide)) | nothing hidden | draft |
| `level`, `source`, `video`, `note`, `tags`, `role` | both | Free text | — | stable |
| `follows`, `leads-to` | figure | Lists of figure links | — | draft |
| `pos` | figure | Couple position before the first step ([§11.5](#115-holds-and-arms)) | not stated | draft |
| `hands` | figure | Hand hold before the first step ([§11.5](#115-holds-and-arms)) | not stated | draft |
| `arms` | figure | The lead's free arms before the first step ([§11.5](#115-holds-and-arms)) | in hold | draft |
| `hold` | figure | Deprecated alias of `pos`, used only when `pos` is absent | — | draft |
| `stepnote` | both | Specification version the block targets, e.g. `0.2` | — | draft |

## 6. Steps

A step line moves one foot. Only the foot and the direction are required.

```
3   LF   fwd:half   Q   turn=1/8R   cbm
│   │    │     │    │   │           └─ flag
│   │    │     │    │   └─ modifier (key=value)
│   │    │     │    └─ count
│   │    │     └─ size (optional)
│   │    └─ direction
│   └─ foot
└─ index (optional)
```

### 6.1 Positional tokens

1. **Index** (optional). An integer, optionally followed by `.`. It is an index only when the
   next token is a foot. It is a display label; it does not reorder steps. If absent, steps
   are numbered from 1 in document order across panels.
2. **Foot** (required). `LF` or `RF`; `L` and `R` are accepted. Always the dancer's own foot.
3. **Direction** (required). A direction token from [§7](#7-directions), optionally followed
   by `:` and a size from [§8](#8-step-size-distance).

### 6.2 Trailing tokens

After the direction, each token is one of the following, in any order:

- a **count** ([§9](#9-timing-and-counts)); at most one per step (`SN015`),
- a **flag**: `cbm`, `cbmp`, `noweight` (alias `nw`), `pivot`,
- a **modifier** `key=value`: `len`, `size`, `turn`, `align`, `fw`, `sway`, `rf`, `hold`,
  `beats`, `pos`, `hands`, `arms`, `note`.

A token that is none of these is an error (`SN016`) and is ignored. An unknown modifier key
is a warning (`SN005`) and is ignored.

### 6.3 Weight

1. At the start, the standing foot is the `weight:` header, else the opposite of the first
   moving foot.
2. If the moving foot is already the standing foot, the processor MUST report `SN060` and
   treat the other foot as standing for that step.
3. After the step, weight transfers to the moving foot unless the step has `noweight`.

## 7. Directions

A direction says where the moving foot lands, measured in the dancer's own frame at the
moment of the step. Directions come in three forms. All forms are **stable** except the
angle form, which is **draft**.

### 7.1 Named directions (foot-relative)

Named directions are written from the moving foot's point of view. "Outward" means toward
the moving foot's own side: left for `LF`, right for `RF`. This is how dancers say steps:
"right foot to the side" always means to the right.

| Token | Aliases | Meaning | Angle (outward-positive) | Base vector from the close point (dx, dy) |
|---|---|---|---|---|
| `fwd` | `forward`, `f` | Forward | 0° | (0, −1) |
| `fs` | `fwd-side`, `forward-side`, `diag-fwd`, `df` | Diagonally forward and outward | 45° | (σ·0.40, −0.70) |
| `side` | `sd` | Sideways, outward | 90° | (σ·0.44, 0) |
| `bs` | `back-side`, `diag-back`, `db` | Diagonally back and outward | 135° | (σ·0.40, +0.70) |
| `back` | `bk`, `b`, `backward` | Backward | 180° | (0, +1) |
| `xf` | `cross-front`, `cross` | Across in front of the standing foot | — | (−σ·0.864, −0.45)* |
| `xb` | `cross-back` | Across behind the standing foot | — | (−σ·0.864, +0.45)* |
| `close` | `cl` | Beside the standing foot | — | (0, 0) |
| `ip` | `in-place`, `replace`, `rec` | Onto the spot where this foot last was | — | n/a |

σ is −1 for `LF` and +1 for `RF`. dy is positive **backward** ([§15.1](#151-coordinate-frame)).
The *close point* is defined in [§15.2](#152-landing-position).

\* For `xf` and `xb`, only the forward/backward component (dy) is scaled by the step size;
the lateral component is fixed, because a cross always crosses the same distance.

`s` is intentionally not an alias for `side` because `S` is the slow count.

### 7.2 Angle directions (body-relative)

Any direction can be written as an angle measured **clockwise from the dancer's forward
direction**, so `90deg` is always to the dancer's right whichever foot moves.

| Written | Means |
|---|---|
| `45deg`, `45°` | 45° clockwise (forward-right) |
| `-45deg`, `-45°` | 45° counter-clockwise (forward-left) |
| `45R`, `45L` | 45° to the right, or to the left |
| `1/8R`, `3/8L` | A fraction of a full circle, to the right or left |
| `180deg` | Straight back |

A bare number is **not** an angle direction, to avoid confusion with counts. Angles are
normalised to (−180°, 180°].

The base vector for an angle φ is:

```
dx = 0.44 · sin(φ)
dy = −cos(φ)
```

This ellipse matches the named directions: `0deg` equals `fwd`, `180deg` equals `back`, and
`90deg` for `RF` equals `side` for `RF`.

> **Note.** An angle toward the standing foot (for example `90deg` on `LF`) lands near or
> across the standing foot. Prefer `xf` or `xb` for crossing steps; angle directions are
> taken literally.

### 7.3 Equivalence table *(non-normative)*

| Angle | `LF` named equivalent | `RF` named equivalent |
|---|---|---|
| `0deg` | `fwd` | `fwd` |
| `-45deg` | `fs` (approx.) | — |
| `45deg` | — | `fs` (approx.) |
| `-90deg` | `side` | — |
| `90deg` | — | `side` |
| `-135deg` | `bs` (approx.) | — |
| `135deg` | — | `bs` (approx.) |
| `180deg` | `back` | `back` |

## 8. Step size (distance)

Every step has a **size**, a multiplier on its base vector, in strides. Size expresses how
far the foot travels. Small sizes describe rhythm work danced almost on the spot;
full and longer sizes describe travelling steps.

### 8.1 Writing a size

A size is written in one of three places. When more than one is present, the first in this
list wins:

1. Suffix on the direction: `fwd:half`, `side:0.5`, `45deg:small`.
2. Modifier: `size=half` or `len=0.5` (`len` and `size` are synonyms).
3. Header default: `size: small`.

If none is present, the default for the dance family applies ([§18.1](#181-dances)).

### 8.2 Size words

| Word | Aliases | Strides | Typical use |
|---|---|---|---|
| `zero` | `none` | 0 | Weight change on the spot (prefer `ip` or `close`) |
| `tiny` | `xs` | 0.125 | Cuban and samba rhythm steps |
| `small` | `sm` | 0.25 | Latin rhythm steps, chasses on the spot |
| `half` | — | 0.5 | Latin travelling, social dance default |
| `three-quarter` | `3q`, `medium`, `md` | 0.75 | Shortened standard steps, e.g. inside of a turn |
| `full` | `normal`, `walk` | 1.0 | A normal walk; standard default |
| `long` | `lg` | 1.25 | Driving or swinging steps |
| `reaching` | `reach`, `xl` | 1.5 | Reaching steps, outside of a turn |
| `extended` | `lunge`, `xxl` | 2.0 | Lunges and split-weight extensions |

A number MAY be used in place of a word: `fwd:0.6`. It MUST be ≥ 0. A negative or unreadable
size is an error (`SN006`); an unknown word is an error (`SN017`) with a spelling suggestion.

`h` is not an alias for `half` because `H` is the heel contact.

### 8.3 Sizes on non-travelling directions

Size is ignored for `close` and `ip`. A renderer MAY show it as a label.

## 9. Timing and counts

Each step carries at most one count. Together with the meter, counts give each step a start
time `t0` and a duration `dur` in beats.

### 9.1 Count forms

| Form | Meaning |
|---|---|
| `1`, `2`, `3`, … | On that beat of the bar |
| `4&`, `2a`, `1e` | The *and* (+0.5), *a* (+0.75), or *e* (+0.25) of that beat |
| `&`, `a` | The *and* or *a* of the previous step's beat |
| `4-1` | A span: one step held from 4 into the next bar's 1 |
| `S` | Slow: 2 beats |
| `Q` | Quick: 1 beat |
| (none) | 1 beat |

### 9.2 Duration algorithm

For each step, in order, the first matching rule gives `dur`:

1. `beats=N` present → N.
2. Count `S` → 2. Count `Q` → 1.
3. Span `a-b` → `((b − a) mod meter) + 1`.
4. Numeric position p, with the next step's numeric position q (the next step of the last
   step is the first step) → `(q − p) mod meter`; if that is 0, `meter`.
5. Otherwise → 1.

A step's position is `(beat − 1) + fraction` for a numeric count, and
`floor(previous position) + fraction` for a lone `&` or `a`. `t0` of the first step is 0
and each next step starts when the previous one ends. The figure's total is the sum of
durations.

### 9.3 Tempo

Tempo is in beats per minute. `tempo: N bars` is multiplied by the meter. Playback time for
beat b is `b × 60000 / tempo` milliseconds.

## 10. Turns and alignment

### 10.1 Turn

`turn=` rotates the dancer's facing **after the foot lands**. Positive is clockwise
(to the right) seen from above.

| Written | Means |
|---|---|
| `turn=90`, `turn=90deg`, `turn=-45` | Degrees; negative is left |
| `turn=1/8R`, `turn=3/8L` | A fraction of a full turn and a side |
| `turn=45R`, `turn=45L` | Degrees and a side |

The `pivot` flag labels a turn made on the standing foot; it does not change geometry
in 0.2.

### 10.2 Alignment

Alignments are directions in the room relative to the LOD. Angles are clockwise from LOD.

| Name | Aliases | Meaning | Angle |
|---|---|---|---|
| `LOD` | — | Facing the line of dance | 0° |
| `DW` | — | Diagonal to wall | 45° |
| `W` | `WALL` | Facing the wall | 90° |
| `DWC` | — | Diagonal to wall against LOD | 135° |
| `ALOD` | `AGAINST`, `AGAINST-LOD` | Against the line of dance | 180° |
| `DCC` | — | Diagonal to centre against LOD | 225° |
| `C` | `CENTRE`, `CENTER` | Facing the centre | 270° |
| `DC` | — | Diagonal to centre | 315° |

Degrees are accepted as `120deg` or `120°`. Names match the nearest alignment within 12.5°
when displayed.

- `enter:` is the facing at the start of the figure, relative to the LOD there.
- `align=X` on a step sets the facing to X after the foot lands, turning the shorter way.
  If both `align=` and `turn=` are present, `align` is applied first and `turn` added.
- `exit:` is the expected facing at the end, measured from the LOD at the start of the
  figure. A mismatch of more than 12.5° is warning `SN072`.

## 11. Footwork and body labels

### 11.1 Contacts

Footwork says which part of the foot reaches the floor, and when. The foot has two zones,
heel (`h`) and forefoot (`t`).

| Atom | Name | Zones |
|---|---|---|
| `H` | Heel | h |
| `T` | Toe | t |
| `B` | Ball | t |
| `IE` | Inside edge of ball | t |
| `F`, `WF` | Flat, whole foot | h, t |

Shorthands: `HT` = `H>T`, `TH` = `T>H`, `BF` = `B>F`, `HF` = `H>F`.
Contacts are joined with `>` (or `-`).

### 11.2 Contact timing

Without times, n contacts are evenly spaced: contact k (0-based) lands at `k/n × dur`.
A single atom MAY carry a time: `@N` (beats from the step start) or `@N%` (percent of the
step). A time on a shorthand is a warning (`SN009`). Times are clamped to `[0, dur]`.
A footwork value that produces `SN009` is ignored and the natural default applies.

### 11.3 Natural defaults

When a step has no `fw=` and the header does not say `footwork: off`, the processor uses
the natural contact for the dance family and direction:

| Direction | standard | tango | latin | social |
|---|---|---|---|---|
| `fwd`, `fs`, `xf` | HT | HF | BF | F |
| `back`, `bs` | TH | TH | BF | F |
| `side` | T | F | BF | F |
| `close` | TH | F | BF | F |
| `xb` | T | TH | BF | F |
| `ip` | F | F | BF | F |

For an angle direction φ, the nearest named direction is used: |φ| ≤ 22.5° → `fwd`,
≤ 67.5° → `fs`, ≤ 112.5° → `side`, ≤ 157.5° → `bs`, else `back`.

### 11.4 Body labels

These are stored and displayed but do not change geometry in 0.2:
`cbm`, `cbmp`, `pivot`, `sway=L|R|0`, `rf=rise|lower|<word>`, `hold=<word>` (a held count),
`note="<text>"`. Unexpected `sway` values are warning `SN013`.

### 11.5 Holds and arms

A figure MAY say how the couple holds each other. There are three parts, each written only
where it **changes**; a change stays in effect until a later step changes it again. The
header gives the state before step 1.

| Part | Header | Step modifier | Values |
|---|---|---|---|
| Position | `pos:` | `pos=` | A position code (below) |
| Hand hold | `hands:` | `hands=` | `L-R`, `R-L`, `R-R`, `L-L`, `BOTH`, `NONE`: the lead's hand first |
| Free arms | `arms:` | `arms=` | `L:<arm>`, `R:<arm>`, or both as `L:<arm>,R:<arm>` |

Position codes, case-insensitive: `CL` closed, `PP` promenade, `CPP` counter promenade,
`OP` outside partner, `OPEN`, `SH` shadow, `FAN`, `HOCKEY` hockey stick, `1H` one hand,
`2H` two hands. Aliases: `closed`, `promenade`, `counter-promenade`, `outside`,
`outside-partner`, `shadow`, `hockey-stick`, `one-hand`, `two-hand`, `two-hands`.
Hand-hold aliases: `LR`, `RL`, `RR`, `LL`, `2H` (= `BOTH`), `0` (= `NONE`).

Arm positions: `in` (in hold), `out` (out to the side), `up`, `fwd`, `hip`, `low`; `-` means
`in`. Aliases: `hold` = `in`, `side` = `out`, `forward` = `fwd`, `down` = `low`. An arm value
without `L:` or `R:` sets both arms. An arm that is never stated is in hold.

An unknown value is warning `SN019`; the value is kept, upper-cased (lower-cased for arms),
and still takes effect. Before step 1 the position and hand hold are *not stated* unless the
header gives them.

For each step a processor MUST derive the **frame** in effect from that step on (`pos`,
`hands`, `arms.L`, `arms.R`) and which of `pos`, `hands`, `arms` the step **changes**. A
modifier that repeats the value already in effect is not a change. A renderer SHOULD mark
changes rather than repeat the frame on every step.

In a pattern ([§14.5](#145-patterns)), a linked figure's header frame applies as a change at
its first step. A pattern with no frame in its own header starts with its first figure's.

The position and hand hold belong to the couple, so the follow shares the lead's. The arms
are each dancer's own: the follow's are mirrored from the lead's ([§12.1](#121-mirroring-rules))
unless an explicit follow section writes them.

## 12. Partnership

A figure is written from the lead's side. If a renderer shows the follow, it derives the
follow part by mirroring unless an explicit `=== follow` section is present.

### 12.1 Mirroring rules

| Lead step | Follow step |
|---|---|
| Foot | The other foot |
| `fwd`↔`back`, `fs`↔`bs`, `xf`↔`xb` | Swapped |
| `side`, `close`, `ip` | Unchanged |
| Angle φ | normalise(φ + 180°) (see below) |
| Count, duration, `noweight`, size | Unchanged |
| `turn=` | Unchanged |
| `align=X` | X + 180° |
| `sway=L`/`R` | Swapped |
| `arms=L:…`/`R:…` | Swapped |
| `pos=`, `hands=` | Shared: the couple's, taken from the lead |
| `fw=` | Not copied; natural footwork for the mirrored direction is used |

For angle directions the follower, facing the leader, travels with the leader: the leader's
forward is the follower's back, and the leader's right is the follower's left. A lead step at
body-relative angle φ therefore becomes a follow step at **φ' = normalise(φ + 180°)** in the
follower's own frame. Mirroring twice MUST return the original step.

### 12.2 Explicit follow

After the lead steps, the line `=== follow` starts the follow section, written with the same
grammar. Step n of the follow section is danced with step n of the lead; the lengths MUST
match (`SN050`). Durations come from the lead. Panel markers in the follow section are
ignored (`SN011`).

### 12.3 Couple placement

The follower starts 1.05 strides in front of the leader, 0.1 stride toward the leader's
right, facing the leader (180°). Each partner is then simulated independently.

## 13. Panels

A line starting with `|` begins a new panel; the rest of the line is its label. Panels group
steps for display. They do **not** change geometry. A marker before the first step names the
first panel. `||` is reserved.

## 14. Routines

### 14.1 Body

One figure link per line: `[[Figure name]]`, optionally followed by `xN` to repeat it.
Names are matched case-insensitively against figure names (and, in a host such as a note
vault, against note titles and aliases). Other text after a link is `SN012`.

### 14.2 Placement

The room is `room:` metres wide by deep, with the origin at the bottom-left. The couple's
centre starts at `start:`. The LOD at any point runs along the nearest wall,
counter-clockwise: east on the bottom wall, north on the right, west on the top, south on
the left. The initial facing is the LOD there plus the `start:` alignment.

Each figure is simulated from the previous figure's end state (feet, facing, weight).

### 14.3 Checks

| Code | Check |
|---|---|
| `SN082` | A linked figure was not found |
| `SN083` | A linked figure has errors and was skipped |
| `SN084` | Figure dance differs from routine dance |
| `SN085` | Couple facing (relative to the LOD where they stand) differs from the figure's `enter` by more than 12.5° |
| `SN086` | The couple's centre leaves the room by more than 0.5 stride |
| `SN087` | A figure's `exit` does not match where it finished |
| `SN088` | A link matches more than one block; the first is used |
| `SN089` | A link leads back to a block that is already being expanded |

### 14.4 Link targets

A figure link names its target the way note links do:

| Form | Finds |
|---|---|
| `[[Name]]` | A block whose `figure:`, `pattern:`, or `routine:` name is *Name*; else, in a host with notes, the note titled *Name* or with alias *Name* |
| `[[Note#Heading]]` | In note *Note*, the block whose closest heading above it is *Heading* |
| `[[Note#Outer#Heading]]` | As above, where *Heading* sits under *Outer* |
| `[[#Heading]]` | The same, in the note that holds the linking block |
| `[[Folder/Note]]` | The note at that path |
| `[[Note#^id]]` | In note *Note*, the block followed by the line `^id` right after its closing fence |

Text after `|` inside the brackets is display text and is ignored. Names and headings match
case-insensitively; headings also ignore punctuation, so `#natural-turn` finds
`## Natural turn`.

For a heading, a processor looks first for blocks directly under it, then for blocks in its
subsections, then for a block in the note whose name equals the heading text. When a link
matches more than one block (two blocks under one heading, a note with several blocks and
no heading in the link, or two figures with the same name and different text) the first in
document order is used and `SN088` is reported; a heading or block id picks a different one.
A block in the linking note wins over same-named blocks elsewhere. A link that matches
nothing is `SN082`.

### 14.5 Patterns

A pattern joins figures into one longer figure, drawn and timed like a figure. Its body lists
figure links (each optionally `xN`), step lines, and panel markers in the order they are
danced:

```stepnote
pattern: Closed changes
dance: waltz
---
[[Waltz turns#LF closed change]]
[[Waltz turns#RF closed change]]
| Forward
1 LF fwd   1
2 RF side  2
3 LF close 3
```

- Each linked figure's steps are timed with its own counts and meter, then follow on from the
  previous figure's end. The geometry is simulated as one figure from the pattern's `enter:`
  (or the first figure's).
- Each linked figure starts a panel labelled with its name; repeats add `(2)`, `(3)`, …
  Panel markers inside a linked figure are kept.
- Steps are numbered through the whole pattern. Diagnostics about linked steps are reported
  on the line of the link.
- A pattern may link other patterns. A routine may link patterns (and other routines); their
  figures are placed one after another as if listed in the routine.
- `SN082`–`SN089` apply as for routines, with `SN085` and `SN087` checked against the
  pattern's own frame.

## 15. Geometry model

### 15.1 Coordinate frame

Positions are in strides on a plane seen from above. **x** grows to the right and **y**
grows **down the page** (toward the dancer's back at the start of a figure). Facing θ is in
degrees clockwise from "up the page". A figure starts with the lead's feet at
`(−0.24, 0)` (LF) and `(+0.24, 0)` (RF), facing 0°. 0.48 stride is the *track width* T.

The rotation of a local vector (dx, dy) by θ is:

```
x' = dx·cos θ − dy·sin θ
y' = dx·sin θ + dy·cos θ
```

### 15.2 Landing position

For a step with moving foot M, standing foot S at position P, facing θ, side sign σ, size L,
and base vector (bx, by) from [§7](#7-directions):

1. If the direction is `ip`, the foot lands where M was last placed.
2. Otherwise the **close point** is `C = P + rot((σ·T, 0), θ)`, and the foot lands at
   `C + rot((L·bx, L·by), θ)`, except for `xf`/`xb`, where it lands at
   `C + rot((bx, L·by), θ)`.
3. After landing, facing is updated: `align=` (shortest way), then `turn=`.
4. The dancer's **centre** after the step is the midpoint of the two feet.
5. The dancer's **weight point** after the step is the position of the foot carrying the
   weight ([§6.3](#63-weight)). A `noweight` step does not move it. Before the first step it
   is the position of the starting standing foot.

### 15.3 Derived per-step values

A renderer MUST compute, for each step: `t0`, `dur`, `x`, `y`, facing `rot` after the step,
centre `cx`, `cy`, weight point `wx`, `wy`, the foot's previous position `from` (for travel arrows), the standing foot
`before`, the contacts with absolute times, and the frame and its changes ([§11.5](#115-holds-and-arms)). These are the fields of `DerivedStep` in the
[model schema](schema/model.schema.json).

## 16. Rendering hints

Rendering hints let a block ask for a view. They are **draft** and never change the meaning
of the steps. A renderer MAY ignore them, and a user setting MAY override them.

### 16.1 `layout`

| Value | Aliases | View |
|---|---|---|
| `progression` | `absolute`, `movement`, `travel` | All steps on one continuous floor-space canvas. Each footprint is drawn where it lands; an arrow shows each foot's travel from its previous position; the dancer's centre is traced as a path. This is the recommended default. |
| `panels` | — | As `progression`, split into one canvas per panel. |
| `in-place` | `relative`, `local` | One small diagram per step in the dancer's own frame, facing up, centred on the standing foot: shows *what the step is*, with travel removed. |

### 16.2 `partner`

`none` or `lead` (lead only), `follow` (follow only, in the follow's own frame), `split`
(lead and follow side by side, each in their own frame), `overlay` (both in the lead's frame).

### 16.3 `show`

A comma-separated subset of `figure`, `timeline`, `table`, `diag`.

### 16.4 Layers: `draw` and `hide`

Movement views are built from layers a reader can turn on and off:

| Layer | Draws |
|---|---|
| `path` | The body path: a line through each step's centre (`cx`, `cy`). |
| `weight` | The weight line: a line through each step's weight point (`wx`, `wy`), starting at the standing foot. It stays still on taps and travels the full rock on a rock step. |
| `arrows` | An arrow per step from `from` to the landing position. |
| `numbers` | Step numbers inside the footprints. |
| `counts` | Counts inside the footprints. |
| `zones` | Heel and toe shading from the contacts ([§11](#11-footwork-and-body-labels)). |
| `marker` | During playback, the marker that moves from foot to foot (and along the body path). |
| `hold` | A marker at each step that changes the position, hand hold or arms ([§11.5](#115-holds-and-arms)). |

*(Non-normative.)* The reference renderer draws the weight line dotted, with each step's
number at the middle of its transfer. During playback it shows only the active step's
transfer and glides a weight marker along it. The weight moves from the start of the step
until the foot's last contact, or 60% of the step if that is later. A `noweight` step's
transfer has zero length, so the marker stays still.

`draw:` is a comma-separated list of the exact layers to draw. `hide:` lists layers to
leave out and is applied after `draw:`. An unknown layer name is warning `SN022`.

## 17. Diagnostics

Each diagnostic has a level (`error` or `warn`), a stable code, a 1-based line number, a
message, and an optional hint. Codes never change meaning. Errors make the offending step or
link unusable; warnings do not. A processor SHOULD offer a spelling suggestion when a token
is within edit distance 2 of a valid one.

| Code | Level | Meaning |
|---|---|---|
| SN001 | error | Line is not a header, step, panel, section, or link |
| SN002 | error | Step has no valid foot |
| SN003 | error | Step has no direction |
| SN004 | error | Unknown direction |
| SN005 | warn | Unknown modifier, ignored |
| SN006 | error | Bad size or `len` value |
| SN007 | error | Bad `turn` value |
| SN008 | error | Bad `align` value |
| SN009 | warn | Footwork could not be read |
| SN010 | error | Unknown `===` section |
| SN011 | warn | Panel marker in the follow section |
| SN012 | warn | Extra text after a figure link |
| SN013 | warn | `sway` is not L, R, or 0 |
| SN014 | error | Bad `beats` value |
| SN015 | warn | Second count on one step |
| SN016 | error | Token is not a count, flag, or modifier |
| SN017 | error | Unknown size word |
| SN018 | warn | Size on `close` or `ip` is ignored |
| SN019 | warn | Unknown position, hand hold, or arm value |
| SN020 | warn | Unknown header key |
| SN021 | error | Header line after the body started |
| SN022 | warn | Unknown rendering hint value |
| SN030 | warn | Steps in a routine are ignored |
| SN031 | error | Figure has no steps (or pattern has neither steps nor links) |
| SN040 | warn | Unknown dance |
| SN041 | warn | No dance |
| SN050 | error | Follow section length differs |
| SN060 | warn | Moving foot already carries the weight |
| SN070 | error | Bad `enter` alignment |
| SN071 | warn | `align=` used without `enter:` |
| SN072 | warn | Declared `exit` does not match |
| SN080 | warn | Missing or bad `room` |
| SN081 | warn | Missing or bad `start` |
| SN082 | error | Linked figure not found |
| SN083 | error | Linked figure has errors |
| SN084 | warn | Dance mismatch in routine |
| SN085 | warn | Facing does not match next figure's `enter` |
| SN086 | warn | Path leaves the room |
| SN087 | warn | Figure `exit` mismatch in routine or pattern |
| SN088 | warn | Link matches more than one block |
| SN089 | error | Link loops back on itself |

## 18. Defaults

### 18.1 Dances

| Key | Name | Meter | Tempo (bpm) | Family | Default size |
|---|---|---|---|---|---|
| `waltz` | Waltz | 3 | 90 | standard | full |
| `tango` | Tango | 4 | 128 | standard | full |
| `viennese-waltz` | Viennese waltz | 3 | 180 | standard | full |
| `foxtrot` | Foxtrot | 4 | 112 | standard | full |
| `quickstep` | Quickstep | 4 | 200 | standard | full |
| `cha-cha` | Cha-cha | 4 | 120 | latin | half |
| `samba` | Samba | 2 | 100 | latin | half |
| `rumba` | Rumba | 4 | 104 | latin | half |
| `paso-doble` | Paso doble | 2 | 124 | latin | full |
| `jive` | Jive | 4 | 176 | latin | half |
| `bolero` | Bolero | 4 | 96 | latin | full |
| `mambo` | Mambo | 4 | 188 | latin | half |
| `swing` | Swing | 4 | 140 | social | half |
| `west-coast-swing` | West Coast Swing | 4 | 112 | social | half |
| `salsa` | Salsa | 4 | 180 | social | half |
| `bachata` | Bachata | 4 | 128 | social | half |
| `hustle` | Hustle | 4 | 116 | social | half |
| `country-two-step` | Country two step | 4 | 180 | social | full |
| `line` | Line dance | 4 | 120 | social | half |

With no dance, meter 4, tempo 100, family `social`, size `full`.

### 18.2 Constants

| Name | Value | Meaning |
|---|---|---|
| `TRACK` | 0.48 | Track width in strides |
| `STRIDE_M` | 0.65 | Metres per stride |
| `FOLLOW_DX` | 0.10 | Follower start offset to the leader's right |
| `FOLLOW_DY` | −1.05 | Follower start offset forward of the leader |
| `ALIGN_TOL` | 12.5° | Alignment matching tolerance |

## 19. Grammar

The normative grammar is in [`grammar.ebnf`](grammar.ebnf) (ISO/IEC 14977 EBNF). Quoted
terminals are case-insensitive. Whitespace between tokens is implied. Semantic rules:

1. A block is a pattern if it has a `pattern:` header; otherwise a routine if it has a
   `routine:` header or any figure link; otherwise a figure.
2. A header line is recognised only before the first body line and only if its first token
   is neither a foot nor an index followed by a foot.
3. The first token of a step is an index only when the second is a foot.
4. A direction token is matched in this order: named direction, then angle form.

## 20. Processing model

A conforming processor performs these stages in order. Each stage is a pure function.

1. **Parse** text → AST and diagnostics ([schema/ast.schema.json](schema/ast.schema.json)).
2. **Resolve** dance, meter, tempo, default size.
3. **Time** steps ([§9.2](#92-duration-algorithm)).
4. **Contacts** ([§11](#11-footwork-and-body-labels)).
5. **Simulate** lead (and follow, if requested) ([§15](#15-geometry-model)).
6. **Check** exit alignment; for routines, the checks in [§14.3](#143-checks).
7. **Render** (out of scope of this specification beyond [§16](#16-rendering-hints)).

## 21. Security and privacy considerations

Stepnote contains no executable content. Processors MUST NOT fetch URLs found in `video:`,
`source:`, or `note=` values. Renderers that emit HTML MUST escape all text taken from a
document. A processor SHOULD bound work on very large inputs (the reference implementation
caps a block at 2,000 steps and a routine at 10,000 expanded steps).

## 22. Versioning and extensibility

- The specification follows [Semantic Versioning 2.0.0](https://semver.org/). Before 1.0.0,
  minor versions MAY break compatibility; such changes are listed in the changelog.
- Unknown header keys and modifiers produce warnings, not errors, so documents written for
  a newer version still render in an older processor.
- Header keys and modifier keys beginning with `x-` are reserved for private extensions
  and MUST NOT produce `SN020`/`SN005`.
- A document MAY declare the version it targets with `stepnote: 0.2`. Processors SHOULD
  warn (`SN020` is not used for this key) only if the major version is unsupported.

---

## Appendix A: Examples

More examples, with rendered output, are in the [usage guide](https://github.com/stepnote-dev/obsidian-dance-step/blob/main/docs/examples.md).

### A.1 Waltz box

```stepnote
figure: Waltz box
dance: waltz
timing: 1 2 3
enter: LOD
exit: LOD
---
| Forward half
1 LF fwd   1
2 RF side  2
3 LF close 3
| Back half
4 RF back  1
5 LF side  2
6 RF close 3
```

### A.2 Angles and sizes

```stepnote
figure: Star points
dance: line
size: half
---
1 RF 45deg        1 noweight
2 RF close        2 noweight
3 RF 90deg        3 noweight
4 RF close        4
5 LF -135deg:small 5
6 RF ip           6
7 LF -45deg:full  7
8 RF 1/8R         8
```

### A.3 Rhythm vs travel

```stepnote
figure: Chasse, on the spot then travelling
dance: cha-cha
---
| On the spot
1 LF side:small 4
2 RF close      &
3 LF side:small 1
| Travelling
4 RF side:full  4
5 LF close      &
6 RF side:reaching 1
```

### A.4 Routine

The routine links two figures:

```stepnote
figure: Slow walks
dance: foxtrot
enter: LOD
exit: LOD
---
1 LF fwd S
2 RF fwd S
3 LF fwd S
4 RF fwd S
```

```stepnote
figure: Corner left
dance: foxtrot
enter: LOD
exit: C        # measured from the LOD at the start; the corner moves the LOD
---
1 LF fwd S turn=1/16L
2 RF fwd S turn=1/16L
3 LF fwd S turn=1/16L
4 RF fwd S turn=1/16L
```

```stepnote
routine: Foxtrot demo
dance: foxtrot
room: 12x8
start: 1.5,1 LOD
---
[[Slow walks]] x3
[[Corner left]]
[[Slow walks]] x2
```

## Appendix B: Changes from 0.1

- Added angle directions ([§7.2](#72-angle-directions-body-relative)).
- Added size words, `size=` modifier, and `size:` header ([§8](#8-step-size-distance)).
- Redefined all landing positions from a single *close point*
  ([§15.2](#152-landing-position)); results equal 0.1 for named directions at full size.
- Added `layout`, `partner`, `show` rendering hints ([§16](#16-rendering-hints)).
- Added `turn=90deg` form, `pivot` flag, `x-` extension keys, and dances.
- Added codes `SN017`, `SN018`, `SN022`.

[RFC 2119]: https://www.rfc-editor.org/rfc/rfc2119
[RFC 8174]: https://www.rfc-editor.org/rfc/rfc8174
