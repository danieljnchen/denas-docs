---
type: SystemOverview
title: DENAS System Overview
description: System overview of DENAS, a double-entry accounting system
generated: { by: agent:claude-opus-5-5, at: 2026-12-05T00:00:00Z }
---

# System Overview
DENAS (Double Entry Accounting System) records finances as a double-entry
ledger. Every movement of money is written down in at least two places, so
the books always balance, and every account's balance is always current.

## Ledgers and accounts
A **Ledger** is one complete set of books, in one currency. A household might
have one; a business would have its own.

Money is recorded in **Accounts**, arranged as a tree under five top-level
accounts, one per type:

| Type | What it holds | Examples |
| --- | --- | --- |
| Assets | What you own | `Assets:Checking`, `Assets:House` |
| Liabilities | What you owe | `Liabilities:Visa`, `Liabilities:Mortgage` |
| Equity | Opening balances and revaluations | `Equity:Opening Balances` |
| Income | Where money comes from | `Income:Salary:Acme` |
| Expenses | Where money goes | `Expenses:Groceries:Costco` |

Assets and liabilities are real-world accounts. Income and expenses are
categories, as fine-grained as you like.

## Transactions
A **Transaction** is one financial event, such as a purchase, a paycheck or a
payment, made of lines that each move an amount in one account. Amounts are
whole numbers of the smallest unit (cents, for USD), and positive means the
account went up in its usual sense. Buying $80.00 of groceries on a card:

| Account | Amount |
| --- | --- |
| `Expenses:Groceries:Costco` | +8000 |
| `Liabilities:Visa` | +8000 |

Paying $500.00 off the card from checking:

| Account | Amount |
| --- | --- |
| `Liabilities:Visa` | -50000 |
| `Assets:Checking` | -50000 |

Every Transaction must keep the books balanced:

    change in assets = change in equity + change in income
                       + change in liabilities - change in expenses

DENAS refuses any Transaction that doesn't, and updates every account's
balance in the same step as the Transaction itself. So "what do we have and
what do we owe" is always a read of the account balances. Transactions can be
edited, for example to move a purchase to the right card during
reconciliation, and deleted. Both keep a record of what changed.

A Transaction can be flagged **needs review** when a person should look at
it, such as one recorded against "a credit card" before saying which. The
review queue lists them.

## Recurring rules
A **Recurring Rule** creates the same Transaction on a schedule, like a
paycheck every other Friday or the mortgage on the 1st. A daily job creates
each one when it comes due. Creating a rule with a start date in the past
fills in the missed ones straight away.

## Architecture
DENAS runs in AWS, on DynamoDB and AWS Lambda, deployed into the user's own
account. See [backend](backend/).

## Interface
DENAS has *no UI*. It is used through a CLI, authenticated through AWS IAM.
For analytics beyond what the CLI's queries offer, a caller dumps the ledger,
or everything changed since a given time, and works on the dump.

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
* Indexes by payee or update time
* Stored totals for parent accounts, and per-account line rows
* Change events for other systems to react to
