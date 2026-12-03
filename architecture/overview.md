---
type: SystemOverview
title: DENAS System Overview
description: System overview of DENAS, a double-entry accounting system
generated: { by: agent:claude-opus-5-5, at: 2026-12-03T00:00:00Z }
---

# System Overview
DENAS (Double Entry Accounting System) records a household's finances as a
double-entry ledger. Each Ledger has a tree of Accounts, and every
Transaction moves amounts between at least two of them so that the
[accounting equation](entities.md#accounting-equation) always holds. Account
balances are kept current on every write, so "what do we have and what do we
owe" is a read, not a calculation.

Recurring Rules create predictable transactions (a paycheck, a mortgage
payment) on a schedule. Transactions that need a person to look at them are
flagged for review.

## Architecture
DENAS is hosted in AWS, backed by DynamoDB and AWS Lambda. It is deployed
into the user's own AWS account. See [backend](backend/).

## Interface
DENAS has *no UI* and is accessed through a CLI, authenticated through AWS
IAM. For analytics beyond what the CLI's queries offer, a caller dumps the
ledger and works on the dump; a household ledger is small enough for that.

## Not yet
These are deliberately left out of the first release, and can be added
without migrating existing data:
* Importing bank and card feeds (Plaid), and matching them to existing
  transactions
* Indexes by payee, tag or update time
* Stored roll-up balances for parent accounts, and per-account line rows
* Change events for other systems to react to
