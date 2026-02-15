# Skills

Skills teach your assistant specific workflows. Each one is independent — build only the ones you need.

## Core Skills (Phase 2)

These are useful for everyone:

- **[Email Triage](email-triage.md)** — Classify and batch-process your inbox with learning rules
- **[Reminders](reminders.md)** — Tasks and calendar events from natural language
- **[Document Management](document-management.md)** — OCR-powered document archive (requires Docker)

## Finance Skills (Phase 3)

For tracking investments and taxes:

- **[Investment Research](investment-research.md)** — Portfolio monitoring, drift alerts, earnings, rebalancing
- **[Tax Advisor](tax-advisor.md)** — Deductions, estimated payments, tax-loss harvesting

## Property Skills (Phase 4)

For rental property owners:

- **[Rental Property](rental-property.md)** — Schedule E tracking, maintenance, receipt linking

## Build Order

Skills are independent, but this order makes the most sense:

```
Email Triage → Reminders → Documents → Portfolio → Tax → Rental
     2a           2b           2c          3a        3b      4
```

Each skill gets more useful when combined with the previous ones. For example, email triage can detect billing emails and feed the subscription tracker, and rental emails can auto-create expense entries.
