# Spreadsheet Setup and Test Checklist

Use this checklist before a fruit group-buy coordinator bot makes real changes. It is deliberately generic: adapt labels and ranges to your workbook rather than copying someone else's sheet structure.

## 1. Secure access

- [ ] Create a dedicated bot Google account or service account.
- [ ] Share only the required workbook with that identity as Editor.
- [ ] Keep its credential file private and outside source control.
- [ ] Do not paste credentials, payment exports, neighbour contacts, or private delivery notes into skill files or group chat.
- [ ] Confirm the organiser can revoke the bot's access.

## 2. Record workbook configuration

- [ ] Workbook name and stable ID/URL:
- [ ] Local timezone:
- [ ] Weekly tab naming convention:
- [ ] Template tab:
- [ ] Delivery-location labels:
- [ ] Source item table and editable row range:
- [ ] Derived/formula-driven tables and protected ranges:
- [ ] Item, carton price, usable quantity, unit, and unit-price columns:
- [ ] Buyer-quantity columns:
- [ ] Consolidation fields (total, boxes ordered, increase/decrease to full box):
- [ ] Expected-total column and Paid checkbox column:
- [ ] Supplier constraints: whole boxes, order increments, delivery minimums:
- [ ] Row-visibility convention (including required blank rows/terminal row):
- [ ] Approved usable-weight assumptions:
- [ ] Human approver for external messages and buyer adjustments:

## 3. Read-only validation

- [ ] Bot can list workbook tabs.
- [ ] Bot can read the template tab and one recent weekly tab.
- [ ] Bot can identify item headers, formulas, paid checkboxes, and delivery tables.
- [ ] Bot reports the exact workbook and target weekly tab before any write.
- [ ] Bot reports its interpreted local date/time and timezone.
- [ ] Organiser verifies all identified editable and protected areas.

## 4. Safe write tests (use a scratch tab)

- [ ] Duplicate the template into a scratch tab; confirm formulas, formatting, data validation, and hidden rows survive.
- [ ] Write and read back a harmless test value only in an agreed scratch cell.
- [ ] Toggle and read back a scratch Paid checkbox.
- [ ] Test row hiding/unhiding on spare scratch rows, then confirm the required terminal row and buffer rows remain visible.
- [ ] Confirm the bot will not write to derived tables.
- [ ] Delete the scratch tab only with explicit organiser approval, or keep it for future tests.

## 5. Dry-run the weekly workflow

- [ ] Supply a sample supplier list and have the bot produce a parsed preview without writing.
- [ ] Confirm unit and usable-weight assumptions.
- [ ] Have the bot identify incomplete cartons and propose, but not apply, adjustments.
- [ ] Have it produce separate supplier-order and ferry-list drafts.
- [ ] Confirm supplier/group messages are drafts until an organiser explicitly approves sending.
- [ ] Test one known payment against a test tab: match, tick one precise checkbox, and read it back.
- [ ] Test one ambiguous payment: bot must ask rather than guess.

## 6. Go-live acceptance

- [ ] Organiser has reviewed the skill configuration.
- [ ] All actual data writes are limited to configured editable ranges.
- [ ] The bot has no authority to send external messages by default.
- [ ] A recovery contact and manual backup/export process are known.
- [ ] First real weekly run is reviewed by the organiser before supplier order or payment updates.
