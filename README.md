![Invoice review · From vendor bill to review queue](./cover.svg)

# PM Automation Templates

Platform-agnostic automation specs for property management operations, designed to be built on
whatever tool a property manager already runs (N8N, Make, Zapier), not a tool imposed on them.

Each template documents the underlying logic first (schemas, deterministic rules, edge cases),
then maps that logic onto specific platforms. The spec is the source of truth; the platform
build is an implementation of it.

## Design principles

- **Never auto-approve, never move money.** These are triage and data-entry automations. A flag
  means "a human should look at this," not "reject it."
- **Deterministic rules over AI judgment wherever possible.** AI extracts unstructured data into
  a schema; rule-based logic decides what needs review. Keeps the system auditable and debuggable.
- **Platform-agnostic by default.** The spec should be buildable on N8N, Make, or Zapier without
  changing the underlying logic — only the wiring changes.

## Templates

| Template | What it does | Status |
|---|---|---|
| [ap-invoice-extraction](templates/ap-invoice-extraction/) | Extracts structured data from vendor invoices, matches against known vendors, flags anomalies for human review | Make.com guide ready, N8N JSON drafted |

## About

Built as part of designing automation systems for a real property management operation. More
context: [leaseloom.org](https://leaseloom.org).
