---
type: SystemDetails
title: DENAS Entities
description: Descriptions of DENAS entities
generated: { by: agent:claude-opus-5-5, at: 2026-12-09T00:00:00Z }
---

# Entities
This doc gives each entity's fields and the rules that define how it
behaves. The [overview](overview.md) introduces them. Limits, validation
details and how each rule is enforced live in denas-base.

## Common rules
Every entity records when it was created and last updated, a `version`, and
a `creator`: a label the caller supplies, recorded but never checked.

On Ledgers, Accounts and Recurring Rules, `creator` records who created the
object and never changes. Only Transactions keep a history, and each entry
records who made that write. Nothing records who later updated, closed,
reopened, moved or deleted an Account, updated a Ledger, or renamed or ended
a Rule.

Rules:
* Every rule in this doc MUST be enforced atomically with the write that
  could break it.
* A caller MAY name the `version` it read; the write MUST then fail if the
  entity has changed since.
* Reads MAY briefly miss a write that has just succeeded. A stale read MUST
  NOT be able to make a balance wrong.

## Ledger
A Ledger is a complete set of books: its Accounts, Transactions and Recurring
Rules.
A Ledger:
* MUST have an id chosen by its creator, unique across the deployment
* MUST have a name and a description
* MUST have one currency, with the number of decimals used to display it.
  Neither changes after the Ledger is created.
* MUST be created with its five top-level Accounts, one of each
  [type](#account-types)

### Deleting a Ledger
Deleting a Ledger deletes everything in it, permanently.

Rules:
* Deleting a Ledger MUST NOT be offered through the interface. Only an
  operator with direct access to the stored data can do it.
* An interrupted delete MUST be safe to run again, and a Ledger's id MUST stay
  taken until everything in it is gone.

A Ledger should not be in use while it is deleted; DENAS does not stop writes
during a delete. See [ledger deletion](backend/ledger-deletion.md).

## Account
An Account is a place amounts are recorded: a bank account, a credit card,
the house, a source of income or a category of spending. Accounts form a tree
under the five top-level Accounts.
An Account:
* MUST belong to a Ledger, and have an id that never changes
* MUST have a name, unique among its siblings, and a path made of its
  ancestors' names joined with `:`, e.g. `Expenses:Groceries:Costco`
* MUST have a parent, unless it is top-level
* MUST have a [type](#account-types) and a Status: OPEN, CLOSED or DELETED
* MUST track its balance
* MAY have a description

An Account can be named by path or by id. Transactions and Recurring Rules
refer to Accounts by id, so renaming or moving an Account never touches them.

### Account types
There are five types: ASSET, LIABILITY, EQUITY, INCOME and EXPENSE.

Rules:
* An Account MUST have its top-level Account's type, so it can only move
  within that subtree.
* A top-level Account MUST NOT be renamed, moved, closed or deleted.

### Balance
Rules:
* An Account's balance MUST be the sum of its own lines, in its
  [natural sign](#natural-signs), and MUST be updated atomically with every
  Transaction write that touches it.
* A parent's stored balance MUST NOT include its children's. Reading an
  Account MUST also return its total: its own balance plus all its
  descendants', added up when it is read.
* A balance MAY be negative, such as an overdrawn account.

### Closing
Closing an Account stops new amounts being recorded on it. Its balance and
existing lines stay.

Rules:
* Closing an ASSET or LIABILITY Account MUST fail unless its balance is zero.
  INCOME, EQUITY and EXPENSE Accounts MAY be closed with any balance.
* An Account MUST NOT be closed while any of its children is open, and no
  Account MAY be created, moved or reopened under a CLOSED parent.
* A CLOSED Account's balance MUST NOT change (see [editing](#editing)).
* A CLOSED Account MAY be reopened.

A balance left on a closed bank account or card means a transaction is
missing, such as a final transfer or a fee, so it must be recorded first.
Income, equity and expense balances are lifetime totals (DENAS has no
year-end close), so a balance there is normal.

### Deleting an Account
Rules:
* An Account MUST NOT be deleted while it has lines or children. Close it
  instead.
* Deleting MUST leave a tombstone (Status DELETED), so a dump of changes sees
  it go, and MUST free its name.

## Natural signs
Every amount is in its Account's natural sign: positive means the Account
went up in the sense its type normally goes up. A card purchase is a positive
expense and a positive liability; paying the card off is a negative liability
and a negative asset. Amounts are whole numbers of the Ledger's smallest
unit.

## Transaction
A Transaction is one financial event: a purchase, a paycheck, a payment, a
revaluation. It is the source of truth for its lines.
A Transaction:
* MUST belong to a Ledger, and have an id generated by DENAS
* MUST have a date: a calendar date, with no time or time zone
* MUST have lines, each naming an Account and an amount, and each with a
  `cleared` flag (the bank agrees with it)
* MUST have a source: MANUAL, RECURRING (naming its Recurring Rule) or PLAID
* MUST have a Status, ACTIVE or DELETED
* MUST have a `needs_review` flag
* MAY have a payee, a memo and tags
* MUST keep a history of its writes: who made each one, and the whole
  Transaction after it. A delete is a write like any other; its entry shows
  the Transaction with Status DELETED.

### Accounting equation
Rules:
* A Transaction MUST name at least two different Accounts, all OPEN when it
  is created, and none with a zero amount.
* Its lines MUST satisfy:

      change in assets = change in equity + change in income
                         + change in liabilities - change in expenses

  That is, amounts on ASSET and EXPENSE Accounts minus those on LIABILITY,
  EQUITY and INCOME Accounts sum to zero. A transfer between two asset
  Accounts is valid.

### Editing
Any part of an ACTIVE Transaction MAY be changed, including its date and
lines. Moving a line to the right Account during reconciliation is an
ordinary edit.

Rules:
* An edit MUST be validated like a new Transaction, and MUST update the
  balances of every Account it touches by the difference.
* Lines on CLOSED Accounts MUST keep their Account and amount. Everything
  else MAY change, including those lines' `cleared` flags.
* Concurrent edits MUST NOT lose an update to a balance.

### Deleting a Transaction
Rules:
* Deleting MUST leave a tombstone (Status DELETED), reversing its lines out
  of the balances, so a dump of changes sees it go.
* A Transaction with a line on a CLOSED Account MUST NOT be deleted until the
  Account is reopened.
* A DELETED Transaction MUST NOT be edited, and MUST NOT appear in listings.

### Review
`needs_review` marks a Transaction a person should look at.

Rules:
* `needs_review` MUST default to true for a Transaction from PLAID, or with a
  line on a top-level Account, e.g. "a credit card" before saying which.
* Any caller MAY set or clear it.
* The Transactions that need review MUST be listable by date.

### Listing
Rules:
* A Ledger's Transactions MUST be listable by date.
* Everything in a Ledger, tombstones included, MUST be readable with its
  update time, so a caller can dump everything changed since a given time.
  A dump MAY leave out what can be rebuilt from the rest, such as the index
  of Account names, which a restore must rebuild from the live Accounts.

## Recurring Rule
A Recurring Rule creates the same Transaction on a schedule, such as a
paycheck every other Friday or the mortgage on the 1st.
A Recurring Rule:
* MUST belong to a Ledger
* MUST have a name, which MAY be changed
* MUST have a schedule (an RFC 5545 `RRULE` for the repeat pattern, a start
  date, and optionally an end date or a count, not both) and a template (the
  Transaction it creates). Neither changes after the Rule is created.
* MUST have a [Status](#rule-status)

Rules:
* Each occurrence MUST create exactly one Transaction, dated the occurrence
  date and naming the Rule. Occurrences are never skipped.
* Creating a Rule MUST create the occurrences already due, including ones
  before today if the start date is in the past.
* Nothing that happens to a Rule MAY change or delete the Transactions it
  created.

To change a schedule or an amount, such as after a raise, end the Rule and
create a new one from the next date.

### Rule status
| Status | Meaning |
| --- | --- |
| ACTIVE | Creating Transactions on schedule. |
| FAILED | DENAS couldn't create an occurrence, e.g. an Account in the template is closed. The occurrences it misses still happened, and are created once it's retried. |
| ENDED | Will never create another Transaction. The Rule stays as a record. |

Rules:
* Only DENAS MAY set a Rule to FAILED. A caller MAY retry a FAILED Rule,
  which makes it ACTIVE and creates the missed occurrences.
* A Rule MUST become ENDED when its schedule runs out. A caller MAY end an
  ACTIVE or FAILED Rule at any time; ending a FAILED Rule gives up its missed
  occurrences.
* ENDED MUST be final. A Rule MUST NOT be deleted on its own; it goes only
  with its Ledger.

There is no pause: a Rule that shouldn't run for a while is ended, and a new
one is created later. Keeping ended Rules means every Transaction's Rule
still resolves. Dates are UTC. How occurrences are created is in
[Recurring](backend/recurring.md).
