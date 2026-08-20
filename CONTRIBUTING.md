# Contributing

This is a specification-only repository. Contributions are changes to the
documents under `10_specs/`, corrections to the community files, or new
conformance checks. There is no application code here.

## Before you write

Read the corpus in the order [001](10_specs/platform_support/001-shared-how-to-read-these-specs.txt)
prescribes. In particular:

- **[006 — Content Boundaries](10_specs/platform_support/006-bsf-content-boundaries.txt)**
  decides whether your sentence belongs in a specification at all. Work
  status, process notes, history narration, and people's names do not merge,
  wherever they appear.
- **[002 — Document Structure](10_specs/platform_support/002-bsf-document-structure.txt)**
  governs the physical form: header block, Status line, section numbering,
  80-column text.
- **[003 — Normative Language](10_specs/platform_support/003-bsf-normative-language.txt)**
  governs every MUST you write.

## How changes are accepted

Every change — including changes that look editorial — takes the same road,
defined in [004 sec 4](10_specs/platform_support/004-bsf-numbering-precedence-and-amendment.txt)
and [007](10_specs/platform_support/007-bsf-authoring-and-audit-gates.txt):

1. You open a pull request. Your own verification is required preparation and
   is never the gate.
2. An independent reviewer applies the 007 audit gates: reference resolution,
   promise delivery, per-item reconciliation, interface injectivity,
   decidable procedures, example consistency, and the disclosure checks.
3. Findings block until resolved. A falling finding count across audit rounds
   is the process working, not a problem.
4. Ratification is ruled by the ratifying authority and recorded in the
   document's own `Status:` line.

Expect your first draft to be blocked. The audit gates exist because the
defects they name reliably survive an author's own review — that is not a
comment on you; it is the reason the format has a gate at all.

## Reporting a defect

A specification defect report is most useful in the shape 007 sec 6 asks of
auditors: the cited text, its location, the conflicting text or recomputed
evidence, and the strongest argument that it is *not* a defect. Open an issue
using the "Specification defect" template.

## Licensing of contributions

Contributions are accepted under the terms of the [LICENSE](LICENSE):
contributors retain copyright in their contributions and grant the Licensors
and all recipients a perpetual, worldwide, royalty-free license to use,
modify, and distribute them under the same terms.
