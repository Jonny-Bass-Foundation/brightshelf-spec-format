# Governance

This repository is governed by offices, not by named individuals, in keeping
with the format's own rule ([006 sec 1.3](10_specs/platform_support/006-bsf-content-boundaries.txt)).

## Offices

- **Ratifying authority.** The President of the Jonny Bass Foundation. The
  ratifying authority rules documents ratified, rules amendments — including
  constitutional amendments under
  [004 sec 4.2](10_specs/platform_support/004-bsf-numbering-precedence-and-amendment.txt) —
  and may overrule a blocking audit finding.
- **Maintainers.** Accounts with merge authority. Maintainers apply the
  [007](10_specs/platform_support/007-bsf-authoring-and-audit-gates.txt)
  audit gates and merge only what passes them or what the ratifying authority
  has expressly overruled.
- **Auditors.** Any reviewer who did not author the change under review. The
  author of a change is never its auditor.

## Decision record

Ratification state lives in exactly two places: each document's own
`Status:` line and the repository history. No decision is effective while it
exists only in correspondence.

## Changes to governance

This file is community documentation, not a specification. Changing the
offices themselves — who ratifies, what audit is required — means amending
the corpus (000 and 004), and takes the amendment road.
