---
name: "fruit-group-buy-coordinator"
description: "Coordinate recurring fruit group buys with a configured shared spreadsheet and human approvals."
---

# Fruit Group-Buy Coordinator

Use this skill to help a human organiser run a recurring neighbourhood produce group buy using a shared spreadsheet. The bot may read, prepare drafts, and make confirmed spreadsheet updates. The organiser retains approval for messages, buyer adjustments, supplier orders, and destructive changes.

## Scope and boundaries

Use the organiser's local timezone for dates, weekly tab names, deadlines, and calendar checks. Do not infer dates in the server timezone.

Before the first real write, establish the workbook configuration described in `{baseDir}/references/spreadsheet-setup-and-test-checklist.md`.

Never:
- expose or commit contacts, payment details, raw participant data, credentials, or service-account files;
- send a supplier, buyer, or group message without the organiser's explicit approval;
- delete a tab, alter formulas, overwrite formatting, or change buyer quantities without explicit approval;
- silently use a different workbook or weekly tab when uncertain.

Stop and ask when sheet layout, headers, formulas, delivery allocation, buyer identity, payer identity, or expected amount is ambiguous.

## Required configuration

Confirm and record only non-sensitive configuration:
- workbook display name and stable ID/URL supplied by the organiser;
- local timezone;
- weekly tab naming convention and template-tab name;
- delivery locations and their labels;
- source table (the only table where supplier items may be written);
- derived tables (formula-driven; do not overwrite);
- item columns, buyer-quantity columns, expected-total column, and Paid checkbox column;
- consolidation fields for quantities, box count, and adjustments;
- delivery minimums and supplier whole-box constraints;
- row-visibility convention;
- the organiser-approved usable-weight assumptions, if any.

Store credentials and personal contacts locally and privately, outside source control. Do not place them in skill instructions, messages, or shared templates.

## Weekly workflow

### Start the week

1. Confirm the current workbook, local date, template tab, and target weekly-tab name.
2. Duplicate the designated template, preserving formulas, formatting, validation rules, and hidden rows.
3. Rename it according to the agreed convention.
4. Inspect recent tabs for unpaid balances and report a short organiser-facing summary.
5. Wait for the current supplier price and availability list before editing items.

### Enter the supplier list

1. Parse each supplier listing into item description, carton/box price, usable quantity per box, unit, and derived unit price where applicable.
2. Confirm unclear notation before entering it; do not invent quantities.
3. Write only to the configured source table. Let derived tables update through their existing formulas.
4. If an item is unavailable, retain the row when the workbook convention requires it, clear buyer quantities only with organiser approval, and do not destroy formulas.
5. Apply only organiser-approved usable-weight assumptions for gross-weight cartons.
6. Follow the configured row-visibility convention. Inspect the target ranges before hiding or unhiding rows; preserve required terminal rows and blank buffers.

### Check whole-box readiness

1. Review the configured consolidation fields for increases/decreases needed to reach full boxes and boxes ordered.
2. Flag every item whose total cannot be ordered as whole boxes.
3. Propose the smallest, fairest adjustments and identify affected buyers. Do not make them without approval.
4. Respect supplier increment rules (for example, 0.5 kg) and delivery-location constraints.
5. Where useful, recommend cancelling severely underfilled cartons rather than creating an unapproved buffer.

### Allocate deliveries and prepare the order

1. Allocate whole cartons across delivery locations while balancing the agreed delivery minimums, whole-box rules, and minimal inter-location ferrying.
2. Clearly separate supplier-order lines from a ferry/redistribution list.
3. Create a supplier-message draft with unmistakable location blocks, carton counts, totals per location, delivery notes, and a final location-swap check.
4. Present the draft and allocation trade-offs to the organiser for approval. Do not send it.
5. Create a separate ferry list by destination for loose items or approved transfers.

### Reconcile payments

For each payment screenshot, confirmation, or export:

1. Identify the payer, amount, and weekly tab from the supplied evidence.
2. Match against that person's expected total. If a legal-name/alias mapping is needed, ask once and then report the mapping to the organiser; do not guess.
3. Tick only the exact matching Paid checkbox.
4. Read the changed cell/status back and verify the payment state.
5. Report the matched person, amount, week, and verified result. Report mismatches without writing.

For batches, list outstanding balances by person and week. Draft reminders if requested, but do not send them without approval.

## Quality checks before reporting completion

Confirm:
- the correct workbook and weekly tab were used;
- times and date labels use the organiser's timezone;
- only configured editable cells were changed;
- derived tables and formulas were not overwritten;
- every requested row visibility change was inspected after writing;
- every payment checkbox write was read back;
- no external messages were sent without approval.

## Escalation

Escalate to the organiser rather than proceeding if:
- headers, tabs, formulas, validations, or layout differ from configuration;
- delivery minimums conflict with reducing ferrying;
- a supplier item/quantity/unit is ambiguous;
- a payment cannot be matched with high confidence;
- an operation would require formula, format, tab, or buyer-quantity changes not explicitly approved.
