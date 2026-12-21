# UnicodeLinebreak

Find where a line of text may be broken, for
[Idyll](https://github.com/idyll-org/Idyll), using the Line Breaking
Algorithm of [UAX #14](https://www.unicode.org/reports/tr14/).

This package is a port of Rust's
[`unicode-linebreak`](https://github.com/axelf4/unicode-linebreak) 0.1.5 by
Axel Forsman, and covers Unicode 15.0.0.

## AI disclosure

UnicodeLinebreak is written with AI coding agents: Anthropic's Claude, through
Claude Code. Most of the code, the tests, the documentation and the commit
messages in this repository were written by an agent, under the direction of the
project's author, who decides the design and what goes in. Read it, and rely on
it, with that in mind.

## Install

In `Idyll.toml`:

```toml
[dependencies]
UnicodeLinebreak = { git = "https://github.com/idyll-org/UnicodeLinebreak", branch = "main" }
```

## Use

```idris
use UnicodeLinebreak (linebreaks, breakProperty, BreakClass, BreakOpportunity)
use Std.Collections.Vector (Vector)

example : (Vector (Int, BreakOpportunity), Bool)
example =
  ( linebreaks "a b \nc",
    -- #[(2, Allowed), (5, Mandatory), (6, Mandatory)]
    breakProperty 11507 == BreakClass.Alphabetic  -- U+2CF3
  )
```

| | |
|---|---|
| `linebreaks s` | every break opportunity in `s`, as a `Vector` of `(offset, Allowed or Mandatory)`. The offset is the byte where the next line would start. The end of a non-empty string always counts as a mandatory break. |
| `breakProperty cp` | the line break class (`BreakClass`) of the code point `cp` |
| `splitAtSafe s` | splits `s` into `(before, after)` at the last point where breaking can restart without looking back. This saves re-scanning the whole string when a long line needs its breaks recomputed near the end. |
| `unicodeVersion` | `(15, 0, 0)` |

`BreakOpportunity`'s constructors, `Allowed` and `Mandatory`, are exported
bare. `BreakClass`'s constructors are written `BreakClass.Alphabetic` and so
on, unless you `use UnicodeLinebreak.BreakClass.*`. Both types have `Debug`
and `PartialEq`.

As in the crate, Complex-Context Dependent characters (Thai, Lao, Khmer, …)
are treated as ordinary letters. Finding breaks inside words in those scripts
needs a dictionary, and this package has none.

## How it's made

- **`src/Tables.idl`** is generated from the crate. It holds the class of every
  code point and the crate's pair table, which encodes the whole algorithm as
  a state machine.
- **`src/Break.idl`** translates the few lines of the crate's `lib.rs` that run
  that state machine; **`src/Lookup.idl`** reads the tables.
- **`src/Cases.idl`** is generated test data: 4,606 strings built from
  characters of every class, plus some real text. The expected break
  opportunities and `splitAtSafe` results come from calling the crate itself,
  and `idyll test` checks that this port matches, on Glade and on Silo
  (`idyll test --release`).

To regenerate, update the version pin in `scripts/generate/Cargo.toml` and run
`scripts/generate.sh`. It needs a Rust toolchain. If the crate's `lib.rs` has
changed, the generator stops so that `src/Break.idl` can be checked against it
first.

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE), like the crate. See
[COPYRIGHT](COPYRIGHT).
