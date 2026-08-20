# Brightshelf Spec Format

The Brightshelf Spec Format (BSF) is a method for writing software
specifications that are sufficient to build from. A corpus written in BSF is
meant to *determine* an implementation: an independent builder, given only the
specifications and their conformance suites, can produce a system that agrees
observably with any other conforming system.

<p align="center">
  <img src="brand/colonel-brightshelf-hero.png" alt="Colonel Brightshelf, the Brightshelf inspector mascot, holding a flashlight" width="380">
</p>

This repository defines BSF — and every document in it is written in the
format it defines. A rule the corpus cannot follow is treated as a defect in
the rule.

## What the format consists of

- **Plain-text, numbered-section documents.** Every requirement is citable as
  `document sec N.M`. The text file is the authority; anything rendered from
  it is a convenience.
- **Defined requirement keywords.** MUST, MUST NOT, SHOULD, SHOULD NOT, and
  MAY are defined terms, binding only in capitals.
- **A constitutional layer.** Each corpus carries one constitution of short,
  numbered invariants that every subordinate rule must satisfy. Conflicts
  resolve upward.
- **Honest boundaries.** A document may say something is *not specified*. It
  may never cite a section, appendix, or document that does not exist.
- **Determining intent, proven by conformance.** Sufficiency is an
  experimental result — an independent implementation passing the published
  suites — never an author's assertion.
- **Independent audit.** No document is ratified on its author's verification
  alone. Named audit gates cover the defect classes that reliably survive
  self-review: semantically dangling references, counts that reconcile in
  total but not per item, interface contracts whose observables cannot
  distinguish the cases they must treat differently, and examples that teach
  a reading the rule forbids.
- **Product-only content.** Specifications state what the product *is*. Work
  status, process, history, and people stay out; repository history carries
  provenance.

## The corpus

| Document | Defines |
|---|---|
| [000 — Shared Constitution](10_specs/platform_support/000-shared-constitution.txt) | Purpose, authority, invariants F1–F10 |
| [001 — How to Read These Specs](10_specs/platform_support/001-shared-how-to-read-these-specs.txt) | Reading order and keyword summary |
| [002 — Document Structure](10_specs/platform_support/002-bsf-document-structure.txt) | Files, headers, sections, cross-references |
| [003 — Normative Language](10_specs/platform_support/003-bsf-normative-language.txt) | Keywords, sentence discipline, closed worlds |
| [004 — Numbering, Precedence, and Amendment](10_specs/platform_support/004-bsf-numbering-precedence-and-amendment.txt) | Number registry, conflict resolution, amendment |
| [005 — Determining Specifications and Conformance](10_specs/platform_support/005-bsf-determining-specifications-and-conformance.txt) | What "determining" means and how it is proven |
| [006 — Content Boundaries](10_specs/platform_support/006-bsf-content-boundaries.txt) | What belongs in a specification |
| [007 — Authoring and Audit Gates](10_specs/platform_support/007-bsf-authoring-and-audit-gates.txt) | The gates every document passes to ratify |

Start with 000, then 003, then read in the order 001 prescribes.

## Status

Every document carries its own `Status:` line, and that line — not this
README — is the authority on what currently binds. The corpus is presently
**Draft 1, pending ratification**.

## Provenance

BSF was extracted from the working practice of the
[Brightshelf](https://jonnybass.org) project, a K-12 discovery-and-creation
platform whose platform, language, runtime, store, and deployment contracts
are written this way. The format earned its rules in use before they were
written down here.

## About the Colonel

Colonel Brightshelf is a canon character of the Brightshelf universe — the
inspector with the flashlight. He appears here under the repository's asset
terms; see [brand/README.md](brand/README.md) and
[TRADEMARKS.md](TRADEMARKS.md).

## License

Licensed under the Hummingbird License v1.6 — free for individuals' personal
use and for educational organizations' noncommercial use; 501(c)(3)
organizations may use it commercially where the use directly benefits an
educational organization or an accredited teacher; other commercial use gets
a one-time 30-day evaluation and then requires a separate paid license. See
[LICENSE](LICENSE) and [LICENSE-SUMMARY.md](LICENSE-SUMMARY.md).
