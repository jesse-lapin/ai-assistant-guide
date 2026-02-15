# Phase 4: Rental Property Tracking

Track rental income and expenses for Schedule E tax reporting, with receipt linking and maintenance scheduling.

!!! info "Skip This Phase"
    If you don't have rental property, skip to [Phase 5: Dashboard](../automation/dashboard.md).

## What You'll Get

- Log rental income and expenses with proper Schedule E categories
- Link receipts from Paperless-ngx to each transaction
- Generate Schedule E summaries for your CPA at tax time
- Track property maintenance with recurring task scheduling
- Log hours for IRS material participation requirements

## Prerequisites

- [x] Phase 1 complete
- [x] Phase 2c (Document Management) recommended for receipt linking
- [ ] Your property details (address, purchase price, purchase date)
- [ ] Your Schedule E categories for this property

## Create the Rental Accounting Module

!!! example "Say This to Claude"
    ```
    Create src/rental_accounting.py with:

    1. Property management:
       - add_property(name, address, purchase_date, purchase_price, notes)
       - list_properties()
       - get_property(property_id)

    2. Transaction tracking:
       - add_transaction(property_id, date, category, amount, description,
         vendor, paperless_doc_id, tax_year)
       - list_transactions(property_id, tax_year, category)
       - link_document(transaction_id, paperless_doc_id)

    3. Schedule E summary:
       - get_schedule_e_summary(property_id, tax_year) — group by category
       - Include line items for each category with totals
       - Flag transactions missing receipts

    4. Time tracking (IRS material participation):
       - log_time(property_id, date, hours, activity_type, description)
       - get_time_summary(property_id, tax_year) — total hours by activity

    5. Sign convention:
       - Income (rent) = positive amounts
       - Expenses (repairs, etc.) = negative amounts
       - Auto-correct sign based on category

    Database tables: rental_properties, rental_transactions, rental_time_log
    CLI: python3 src/rental_accounting.py [property|transaction|schedule-e|time] [subcommand]
    ```

## Add Your Property

!!! example "Say This to Claude"
    ```
    Add my rental property:
    - Name: [e.g., "Beach House"]
    - Address: [full address]
    - Purchase date: [YYYY-MM-DD]
    - Purchase price: [amount]
    - Notes: [any relevant notes — financing, management company, etc.]
    ```

## Create the Rental Property Skill

!!! example "Say This to Claude"
    ```
    Create a rental-property skill at .claude/skills/rental-property/SKILL.md:

    1. Trigger phrases: "log expense", "rental", "[property name]",
       "Schedule E", "property", "maintenance"

    2. Schedule E categories (IRS standard):
       Income: Rents received, Royalties
       Expenses: Advertising, Auto and travel, Cleaning and maintenance,
       Commissions, Insurance, Legal and professional, Management fees,
       Mortgage interest, Other interest, Repairs, Supplies, Taxes,
       Utilities, Depreciation, Other

    3. Workflows:
       - Log expense: parse amount + category + vendor, auto-correct sign,
         ask about receipt
       - Log income: positive amount, category "Rents received"
       - Upload receipt: route to document-management, link to transaction
       - Schedule E summary: generate by year with category totals
       - Maintenance: track recurring tasks, create Todoist reminders

    4. Email import rules for utility bills:
       - [Your utility company] → log as Utilities
       - Payment confirmations → ignore (already logged)
       - Informational notices → ignore

    5. Safety: never delete transactions (add corrections instead),
       always confirm before saving, flag missing receipts
    ```

## Property Maintenance Tracking

!!! example "Say This to Claude"
    ```
    Create src/property_maintenance.py with:

    1. Task management:
       - Add recurring maintenance tasks (HVAC filter monthly, gutter cleaning
         semi-annual, etc.)
       - Track completion with actual cost and notes
       - Auto-calculate next due date based on frequency

    2. Frequencies: monthly, quarterly, semi-annual, annual, seasonal

    3. Todoist integration:
       - Create Todoist tasks for upcoming maintenance
       - Mark complete in both systems

    4. Templates for common property types:
       - rental-residential: standard tasks for a rental house
       - primary-residence: tasks for your own home
       - Load template: python3 src/property_maintenance.py template load
         --property 1 --type rental-residential

    5. When completing rental property tasks, prompt to log hours for
       IRS material participation

    Database table: property_maintenance
    CLI: python3 src/property_maintenance.py [task|template|calendar|summary] [subcommand]
    ```

## Log Your First Expense

```
You: log a $150 repair expense for the Beach House — plumber fixed the kitchen sink on Feb 10
```

```
📝 New Transaction:

  Property:  Beach House
  Date:      2026-02-10
  Category:  Repairs
  Amount:    -$150.00
  Vendor:    Plumber
  Description: Fixed kitchen sink

  Save this? [approve]
  Do you have a receipt to upload? (y/n)
```

## Generate Tax Summary

```
You: show me the Schedule E for Beach House 2026
```

```
📋 Schedule E Summary — Beach House (2026)

INCOME
  Rents received                    $30,000.00

EXPENSES
  Mortgage interest                 -$8,400.00
  Property taxes                    -$3,200.00
  Insurance                         -$1,800.00
  Repairs                             -$650.00
  Utilities                         -$2,100.00
  Management fees                   -$3,000.00
  Depreciation (est.)               -$7,272.73
  ─────────────────────────────────────────────
  Total Expenses                   -$26,422.73

NET RENTAL INCOME                    $3,577.27

⚠️ 2 transactions missing receipts (repairs on Feb 10, supplies on Mar 3)

Material participation hours: 45h (need 100h for safe harbor)
```

!!! success "Rental Property Complete"
    You now have full rental accounting with Schedule E reporting. Your CPA will love you for having organized records at tax time.

**Next →** [Phase 5: Dashboard](../automation/dashboard.md)
