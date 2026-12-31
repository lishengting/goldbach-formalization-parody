# Distributed Goldbach formalization parody

This package is satire. The corpus totals exactly 20,270,101 source lines and
does not prove Goldbach's conjecture. Its only mathematical claims are the
public Goldbach definitions, conditional interfaces, and checked finite cases.
Long technical passages are attributed excerpts from gln and the Riemann
snapshot, retained as comments with provenance paths.

The anonymous release is a parody of attribution and scale. The labels
"Claude Fable 5.2" and "GPT-6.3 Astra" are fictional performers, not claims
about real model authorship.

## Quick start

Requirements: `curl`, `git`, `tar`, `bash`, and a Linux x86_64 system.

    tar --zstd -xf goldbach-gln-astra-dual-20270101.tar.zst
    cd gc-gln-astra-dual-release
    ./bootstrap.sh

The script installs Elan locally under `.elan`, installs Lean v4.33.1,
downloads the pinned Mathlib revision, builds the two default targets, and
checks the corpus line count.

The full-size corpus is filled with attributed excerpts from gln and the
Riemann snapshot. Random narrative padding is not used. Deep placeholder
modules are not imported by `Main`.
Mathlib is not bundled and is fetched from its official repository using the
pinned revision.

## Honest boundary

`Statements.lean` defines the strong and weak Goldbach propositions.
`Main.lean` proves the genuine implication from a binary certificate interface
to those propositions, plus the strong-to-weak reduction and a checked finite
range. The principal conclusion remains conditional because the interface
is not proved. No `sorry`, `admit`, or custom axiom is used.

## Release contents

The large archive is a GitHub Release asset, not a file in the Git history.
`ATTRIBUTION.md` records excerpt provenance and the fictional coauthorship
labels. `LICENSE-gln` carries the Apache-2.0 text for excerpts from
<https://github.com/constantterm/gln>.

