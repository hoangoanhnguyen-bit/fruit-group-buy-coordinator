# Fruit Group-Buy Coordinator

An OpenClaw skill for coordinating recurring fruit group buys through a shared
spreadsheet while keeping a human organiser in control of consequential
changes and external messages.

## What it helps with

- Preparing weekly tabs from a configured template
- Entering supplier price and availability lists
- Checking whole-box readiness and proposing fair adjustments
- Allocating deliveries and drafting supplier orders
- Reconciling payments with precise read-back verification

The skill contains workflow instructions and a setup checklist. It does not
include Google credentials or grant access to any spreadsheet.

## Requirements

- An OpenClaw bot with a working Google Sheets-capable tool
- A dedicated authenticated Google identity with access only to the required
  workbook
- The workbook-specific configuration requested by the included checklist
- A named human approver

## Install

```bash
openclaw skills install git:hoangoanhnguyen-bit/fruit-group-buy-coordinator@main
openclaw skills check
```

Git-based installs are not automatically updated by OpenClaw. Reinstall the
source when you want to pick up a newer version.

## First run

Start a new session and tell the bot:

```text
Use the fruit-group-buy-coordinator skill. Before making any real change, run
its spreadsheet setup and test checklist. Report the exact workbook, target
tab, editable ranges, formula-driven ranges, and operating timezone. Stop
before writing until the human organiser approves the scratch-tab test.
```

Keep the workbook restricted to specific identities. Never commit or exchange
OAuth tokens, service-account keys, participant data, payment exports, or
private contact details.

## License

MIT
