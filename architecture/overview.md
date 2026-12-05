---
type: SystemOverview
title: DENAS System Overview
description: System overview of DENAS, a double-entry accounting system
generated: { by: agent:claude-opus-5-5, at: 2026-12-05T00:00:00Z }
---

# System Overview
DENAS (Double Entry Accounting System) records finances as a double-entry
ledger. Each Ledger has a tree of Accounts, and every
Transaction moves amounts between at least two of them so that the
[accounting equation](entities.md#accounting-equation) always holds. Account
balances are kept current on every write, so "what do we have and what do we
owe" is a read of the accounts, plus a quick roll-up of parents.

Recurring Rules create predictable transactions (a paycheck, a mortgage
payment) on a schedule. Transactions that need a person to look at them are
flagged for review.

## Architecture
DENAS is hosted in AWS, backed by DynamoDB and AWS Lambda. It is deployed
into the user's own AWS account. See [backend](backend/).

## Interface
DENAS has *no UI* and is accessed through a CLI, authenticated through AWS
IAM. For analytics beyond what the CLI's queries offer, a caller dumps the
ledger and works on the dump.

## Scale
DENAS is sized for ledgers with up to tens of thousands of transactions a
year, such as a household's or a small business's. Each Ledger is kept
together, and dumps read the whole of it, so a much busier ledger would be
slower and costlier to dump. This is accepted: it costs only high-volume
users, who would want indexes DENAS doesn't have yet.

## Not yet
These are deliberately left out of the first release:
* Importing bank and card feeds (Plaid), and matching them to existing
  transactions
* Indexes by payee or update time, which can be added without migrating
  existing data
* Stored roll-up balances for parent accounts, and per-account line rows,
  which would need existing data backfilled
* Change events for other systems to react to

Filtering by tag is left to the reader or a dump. Tags are a list on the
Transaction, which can't be indexed as it stands.
