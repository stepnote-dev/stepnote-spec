# Stepnote specification

Stepnote is an open, plain-text notation for dance footwork: one line per step, readable
without any software, and precise enough to render footprint diagrams, timelines,
animations, and floor plans.

```stepnote
figure: Waltz box
dance: waltz
1 LF fwd   1
2 RF side  2
3 LF close 3
4 RF back  1
5 LF side  2
6 RF close 3
```

| | |
|---|---|
| Current version | **0.2.0 (draft)** |
| Specification | [stepnote.md](stepnote.md) |
| Grammar | [grammar.ebnf](grammar.ebnf) |
| AST schema | [schema/ast.schema.json](schema/ast.schema.json) |
| Derived model schema | [schema/model.schema.json](schema/model.schema.json) |
| Conformance suite | [conformance/](conformance/) |
| Changelog | [CHANGELOG.md](CHANGELOG.md) |
| How to propose changes | [CONTRIBUTING.md](CONTRIBUTING.md) |
| License | [AGPL-3.0-only](LICENSE), as is the reference implementation. |

## Repository layout

```
stepnote.md               normative specification
grammar.ebnf              normative grammar
schema/                   JSON Schemas for the AST and the derived model
conformance/              *.stepnote inputs with expected *.ast.json and *.model.json
proposals/                change proposals (SEPs), one file each
CHANGELOG.md
CONTRIBUTING.md
LICENSE
```

## Implementations

| Implementation | Language | Version | Notes |
|---|---|---|---|
| [obsidian-dance-step](https://github.com/stepnote-dev/obsidian-dance-step) | TypeScript | 0.2.0 | Reference implementation and Obsidian plugin. `src/core` has no dependencies and runs in Node or a browser. |

To add an implementation, open a pull request that adds a row and states the conformance
suite result.

## Running the conformance suite

Each `conformance/NNN-name.stepnote` has an expected `NNN-name.ast.json` and, for figures,
`NNN-name.model.json`. An implementation passes a case when its AST equals the expected AST
(ignoring `msg` and `hint` text in diagnostics, which are not normative) and its model
values are within the tolerances in [§1](stepnote.md#1-conformance).

The reference implementation runs the suite with `npm test`, reading this repository from a
sibling checkout (`../stepnote-spec`) or from the path in `STEPNOTE_SPEC`. It also regenerates
the expected files with `npm run conformance:update`; review that diff before committing it.
