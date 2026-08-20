# Security

This repository contains specifications only — no executable application
code. Its security surface is the accuracy of its documents.

## What to report here

- A specification whose faithful implementation would produce a vulnerability
  — a disclosure boundary drawn wrongly, a trust-boundary rule that admits a
  repair instead of a rejection, an authentication contract that fails open.
- Credential material, secrets, or personal information appearing anywhere in
  the repository or its history.

Both are treated as security reports, not ordinary defects.

## How to report

Email **support@jonnybass.org** with the document number, section, the text
at issue, and the consequence you foresee. Please do not open a public issue
for a report whose details would help someone exploit an implementation
before the specification is amended.

You will receive an acknowledgment, and the report will be handled through
the amendment process with the audit gates of
[007](10_specs/platform_support/007-bsf-authoring-and-audit-gates.txt)
applied. Reporter credit is given on request once resolved.

## Scope note

Implementations of specifications written in this format have their own
security processes. A vulnerability in an implementation belongs to that
implementation's repository unless the specification itself required the
vulnerable behaviour — in which case it belongs here, and we want it.
