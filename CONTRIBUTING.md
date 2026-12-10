# Contributing to the Stepnote specification

Thank you for helping. Stepnote is meant to be written by dancers, so the most valuable
contributions are real figures that the notation cannot express well.

## Kinds of change

| Change | Process |
|---|---|
| Typo, clarification, broken link | Pull request. |
| New example or conformance case | Pull request with the `.stepnote` file and its expected JSON. |
| New syntax, new meaning, or a change to derived geometry or timing | A Stepnote Enhancement Proposal (SEP). |

## Stepnote Enhancement Proposals

1. Copy [`proposals/0000-template.md`](proposals/0000-template.md) to
   `proposals/0000-short-name.md` and fill it in.
2. Open a pull request. Discussion happens on the pull request.
3. When the editors accept it, the proposal gets a number, the spec text is updated in the
   same pull request, and conformance cases are added.
4. Accepted proposals are listed in the [changelog](CHANGELOG.md) under the version that
   includes them.

A proposal SHOULD include:

- the problem, with at least one real figure that motivates it,
- the proposed syntax and its exact meaning,
- how it interacts with mirroring, timing, and routines,
- backward compatibility: what an older processor does with the new syntax,
- conformance cases.

## Design principles

When proposals conflict, these decide:

1. **Typable from memory.** Common steps need no punctuation beyond spaces.
2. **Readable without software.** A dancer with no plugin should understand a block.
3. **Dancer's frame.** Positions are relative to the standing foot and the body, never
   written as coordinates.
4. **Forgiving.** Unknown things warn and are kept; only unusable steps are errors.
5. **One meaning.** No token means two things in the same position.

## Editors

The editors are the maintainers of this repository. Decisions are made by rough consensus
on the pull request; if consensus is not reached, the editors decide and record why.

## Code of conduct

Be kind, assume good faith, and keep discussion about the notation.
