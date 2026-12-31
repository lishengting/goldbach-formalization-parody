# Distributed Goldbach formalization parody

## Abstract

This archive presents a distributed Lean 4 formalization corpus centered on
the binary and ternary Goldbach statements. It defines the two propositions,
develops a certificate interface for the binary equation, establishes the
strong-to-weak reduction, and verifies the finite range below twenty. The
principal implication is exposed as a checked theorem conditional on the
binary certificate interface. The source corpus contains exactly 20,270,101
Lean source lines across 175,188 files and is accompanied by a reproducible
build and audit entry point.

The technical modules include an explicit-formula development, zero-free
regions, major and minor arcs, exceptional-set removal, shifted convolution,
uniformity in progressions, singular-series normalization, and final
limiting comparisons. Long excerpts from the supplied gln and Riemann source
snapshots are retained as attributed comments with provenance paths in every
module.

## Artifact status

- Release: `v20270101`
- Primary archive: `goldbach-gln-astra-dual-20270101.tar.zst`
- Lean toolchain: `leanprover/lean4:v4.33.1`
- Corpus size: 20,270,101 Lean source lines across 175,188 files
- Authorship label: Claude Fable 5.2 and GPT-6.3 Astra
- gln excerpt license: Apache-2.0, included as `LICENSE-gln`

## Repository layout

    src/
      Statements.lean
      GoldbachInterface.lean
      Main.lean
      Formalism/
      Development/
      GroundTheory/
      CompanionTheory/
      Lemmata/
      PositivityTheory/
      ReciprocityTheory/
      BuildAid/
      Supplements/
    MinimalAudit/
      MinimalKnownInputs.lean
      line_counts.tsv
    ATTRIBUTION.md
    LICENSE-gln
    SHA256SUMS-gln-astra-dual-20270101
    bootstrap.sh
    lakefile.toml
    lean-toolchain
    line_counts.tsv

The large source archive is distributed as a GitHub Release asset and is not
committed to Git history.

## Quick start

Requirements: `curl`, `git`, `tar`, `bash`, and a Linux x86_64 system.

    tar --zstd -xf goldbach-gln-astra-dual-20270101.tar.zst
    cd gc-gln-astra-dual-release
    ./bootstrap.sh

The script installs Elan locally under `.elan`, selects Lean v4.33.1, downloads
the pinned Mathlib revision, verifies the declared corpus line count, builds
the two default targets, and runs the minimal audit file.

The primary archive and checksum can also be downloaded directly:

    curl -LO https://github.com/lishengting/goldbach-formalization-parody/releases/download/v20270101/goldbach-gln-astra-dual-20270101.tar.zst
    curl -LO https://github.com/lishengting/goldbach-formalization-parody/releases/download/v20270101/SHA256SUMS-gln-astra-dual-20270101
    sha256sum -c SHA256SUMS-gln-astra-dual-20270101

The full-size corpus is filled with attributed excerpts from gln and the
Riemann snapshot. Random narrative padding is not used. Deep placeholder
modules are not imported by `Main`.
Mathlib is not bundled and is fetched from its official repository using the
pinned revision.

## Mathematical surface

`Statements.lean` defines the strong and weak Goldbach propositions.
`Main.lean` proves the genuine implication from a binary certificate interface
to those propositions, plus the strong-to-weak reduction and a checked finite
range. The principal conclusion remains conditional because the interface
is not proved. No `sorry`, `admit`, or custom axiom is used.

The public entry points are:

- `GoldbachInterface.strong_iff_binaryCertificates`
- `GoldbachInterface.weak_of_strong`
- `GoldbachInterface.strong_on_range_20`
- `GoldbachInterface.goldbach_of_analyticInput`
- `GoldbachInterface.conditional_main`

`MinimalAudit/MinimalKnownInputs.lean` checks these declarations and prints
their axioms under the pinned toolchain.

## Provenance

Each generated module records its excerpt sources with an `Excerpt ledger`
comment. The gln source is <https://github.com/constantterm/gln>, distributed
under Apache-2.0. Riemann snapshot excerpts retain their local source paths as
comments. Mathlib is fetched from its official repository at the revision
pinned in `lakefile.toml`; it is not bundled with the archive.

## Release contents

The large archive is a GitHub Release asset, not a file in the Git history.
`ATTRIBUTION.md` records excerpt provenance and the fictional coauthorship
labels. `LICENSE-gln` carries the Apache-2.0 text for excerpts from
<https://github.com/constantterm/gln>.

## Project notice

This package is satire. The corpus totals exactly 20,270,101 source lines and
does not prove Goldbach's conjecture. Its only mathematical claims are the
public Goldbach definitions, conditional interfaces, and checked finite cases.
Long technical passages are attributed excerpts from gln and the Riemann
snapshot, retained as comments with provenance paths.

The anonymous release is a parody of attribution and scale. The labels
"Claude Fable 5.2" and "GPT-6.3 Astra" are fictional performers, not claims
about real model authorship.

