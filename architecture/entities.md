---
type: SystemDetails
title: DENAS Entities
description: Descriptions of DENAS entities
generated: { by: agent:claude-opus-5-5, at: 2026-12-05T00:00:00Z }
---

# Entities
## Common fields
Every entity records when it was created and last updated (UTC), a `version`
and a [creator](#creator).

Rules:
* `updated_at` MUST change on every write to an entity, including writes DENAS
  makes as a side effect, so a dump of changes sees them.
* `version` MUST increase on every update a caller makes. Counters, balances
  and next dates that DENAS maintains as a side effect of other writes MUST
  NOT change it, so a version-fenced update is not failed by unrelated
  activity.
* A write that names a `version` MUST fail if the entity has changed since.

### Consistency
Rules:
* Listings, and reads of a single entity, MAY briefly miss a write that has
  just succeeded, except where a rule below says otherwise.
* Resolving an Account [path](#account-ids-and-names) MUST see every rename
  and move that has already succeeded.
* A write that changes an entity based on its stored state, such as editing
  or deleting a Transaction, MUST apply only if the entity is still at the
  version it read. DENAS does this itself whether or not the caller names a
  version, and on a conflict re-reads and tries again. A caller that named a
  version gets the conflict instead.
* Every other rule in this doc MUST be checked atomically with the write that
  could break it.

So a stale read can show something briefly out of date, or make a write fail
cleanly, but cannot make balances wrong.

## Creator
Every entity a caller creates records a `creator`: who or what created it.

DENAS has no user model. Access is plain AWS IAM, so `creator` is a label
supplied by the caller, not an identity DENAS establishes.

Rules:
* A creator MUST be a non-empty string of at most 256 characters.
* A creator MUST be supplied when the entity is created, and MUST NOT change
  afterwards.
* A request that edits or deletes a Transaction MUST also carry a creator
  label, recorded in that Transaction's [history](#editing).
* A creator MUST NOT be treated as authenticated. DENAS enforces nothing on
  the basis of it.

## Amounts
An amount is a whole number of the Ledger's smallest currency unit, e.g.
cents for USD.

Rules:
* An amount MUST be an integer. DENAS never stores fractional amounts.

## Ledger
A Ledger is a complete set of books: its Accounts, Transactions and Recurring
Rules. Separate sets of books, such as a household's and a business's, are
separate Ledgers.
A Ledger:
* MUST have an id, a name (at most 128 characters) and a description
* MUST have a currency: a free-form label (e.g. `USD`) and a number of
  `decimals`, used only to display and parse amounts
* MUST have a [creator](#creator)
* MUST be enumerable together with every other Ledger

### Currency
Rules:
* A Ledger MUST hold one currency. Amounts in different currencies are never
  mixed in one Ledger.
* A Ledger's currency and `decimals` MUST NOT change after it is created.

Changing `decimals` would change what every stored amount means: from 2 to 0,
every amount would display 100 times larger.

### Ledger ids
Rules:
* A ledger id MUST be supplied by the caller, and MUST be unique. Creating a
  Ledger with an id already in use MUST fail rather than replace it.
* A ledger id MUST be between 1 and 64 characters drawn from
  `[A-Za-z0-9_-]`.

### Top-level accounts
Rules:
* Creating a Ledger MUST create its five top-level Accounts, one of each
  [type](#account-types), atomically with the Ledger: `Assets`,
  `Liabilities`, `Equity`, `Income` and `Expenses`.

### Deleting a Ledger
Deleting a Ledger deletes everything in it: its Accounts, Transactions and
Recurring Rules. It is permanent, and is not refused because the Ledger has
contents.

Rules:
* Deleting a Ledger MUST NOT be offered through the interface. Only an
  operator with direct access to the stored data can run it, so permission to
  use DENAS is never permission to delete a Ledger.
* An interrupted delete MUST be safe to run again, and running it again MUST
  finish the job.
* A Ledger MUST remain visible, and its id MUST remain in use, until
  everything in it is gone, so a new Ledger never inherits leftovers.

A Ledger should not be in use while it is deleted. DENAS does not stop writes
during a delete; that would cost a check on every write. How it is done is in
[ledger deletion](backend/ledger-deletion.md).

## Account
An Account is a place amounts are recorded: a bank account, a credit card,
the house, a stock, a source of income or a category of spending. Accounts
form a tree under the five top-level Accounts.
An Account:
* MUST belong to a Ledger
* MUST have an id, a name and a [type](#account-types)
* MUST have a parent Account, unless it is top-level
* MUST have a Status: OPEN, CLOSED or DELETED
* MUST track its balance, from its own lines only
* MUST track how many transaction lines it has (`num_lines`), and how many of
  its children are not DELETED (`num_children`) and are OPEN
  (`num_open_children`)
* MAY have a description

### Account types
There are five types: ASSET, LIABILITY, EQUITY, INCOME and EXPENSE.

Rules:
* An Account MUST have its top-level Account's type. Type is never chosen for
  a child, and never changes.

Assets and Liabilities are real-world accounts: bank accounts, cards, the
house, each stock. Income and Expenses are categories: an employer, a
grocery store, "Utilities". Equity holds opening balances and revaluations.

### Account ids and names
Rules:
* An account id MUST be a UUIDv7 generated by DENAS, and MUST NOT change.
* A name MUST be non-empty, at most 128 characters, and MUST NOT contain `:`
  or `#`.
* Names MUST be unique among siblings that are not DELETED, ignoring case.
* An Account MUST be addressable by its path, its names from the top joined
  with `:`, e.g. `Expenses:Groceries:Costco`, as well as by its id. Every
  operation accepts either, and every response includes both.
* Transactions and Recurring Rules MUST reference Accounts by id, so renaming
  or moving an Account never touches them.

### The tree
Rules:
* A new Account's parent MUST be OPEN.
* An Account MAY move to a different parent only within the same top-level
  Account, and only to an OPEN parent.
* An Account MUST NOT move under itself or any of its descendants.
* A top-level Account MUST NOT be renamed, moved, closed or deleted.

### Balance
An Account's balance is the sum of the amounts on its own transaction lines,
in its [natural sign](#natural-signs).

Rules:
* Every write to a Transaction MUST apply the change it makes to the balance
  and `num_lines` of every Account it touches, atomically with the write.
* A parent's balance MUST NOT include its children's. Totals for a subtree
  are rolled up by the reader.
* A balance MAY be negative. An overdrawn asset or a credit balance on a card
  is real, and DENAS records it rather than refusing the write.

### Closing
Closing an Account stops new lines being recorded on it. Its balance and
existing lines stay, and still count toward its parent's total.

Rules:
* A CLOSED Account MUST NOT be named by a line on a new Transaction. Edits to
  existing Transactions follow the [editing](#editing) rules for CLOSED
  Accounts.
* Closing an Account MUST fail while any of its children is OPEN.
* Closing an ASSET or LIABILITY Account MUST fail unless its balance is zero.
* An INCOME, EQUITY or EXPENSE Account MAY be closed with any balance.
* A CLOSED Account MAY be reopened, whatever its type or balance, if its
  parent is OPEN. Reopening makes it OPEN again, as if it had never been
  closed.

An asset or liability is a real-world account, so a balance left on one the
bank has closed means a transaction is missing, such as a final transfer or a
closing fee. Record it first. Income, equity and expense balances are lifetime
totals (DENAS has no year-end close), so a nonzero balance there is normal.

### Deleting an Account
Deleting an Account leaves a tombstone, as [deleting a
Transaction](#deleting-a-transaction) does, so a dump of changes sees it go.

Rules:
* Deleting an Account MUST fail while its `num_lines` or `num_children` is
  nonzero. Deleting never moves or removes lines; close the Account instead.
* Deleting MUST set the Status to DELETED and free its name.
* A DELETED Account MUST NOT be reopened, renamed, moved, or named by a line,
  and MUST NOT appear in the tree or resolve by path.

## Natural signs
Every amount on a line is in the Account's natural sign: positive means the
Account went up in the sense its type normally goes up. In a USD Ledger, an
$80.00 card purchase is `Expenses:Groceries` +8000 and `Liabilities:Visa`
+8000. Paying $500.00 off the card from checking is `Liabilities:Visa` -50000
and `Assets:Checking` -50000.

## Accounting equation
Every Transaction MUST satisfy:

    change in assets = change in equity + change in income
                       + change in liabilities - change in expenses

Equivalently, the line amounts on ASSET and EXPENSE Accounts minus those on
LIABILITY, EQUITY and INCOME Accounts sum to zero. A transfer between two
asset Accounts is valid: the change in assets is zero.

## Transaction
A Transaction is one financial event: a purchase, a paycheck, a payment, a
revaluation. It is the source of truth for its lines.
A Transaction:
* MUST belong to a Ledger
* MUST have a date: a plain calendar date, with no time or time zone
* MUST have lines, each naming an Account and an amount
* MUST have a source: MANUAL, RECURRING or PLAID
* MUST name the Recurring Rule that created it if its source is RECURRING,
  and only then
* MUST have a Status, ACTIVE or DELETED
* MUST have a `needs_review` flag
* MAY have a payee, a memo and tags (free text)
* MUST keep the history of its writes

Each line also has a `cleared` flag: the bank agrees with it. There is no
per-line memo.

### Transaction ids
Rules:
* A transaction id MUST be a UUIDv7 generated by DENAS, not supplied by the
  caller.

### Validation
Rules:
* A Transaction's lines MUST name at least two distinct Accounts, and no line
  MAY have a zero amount. Several lines MAY name the same Account.
* Every line MUST name an Account in the same Ledger, and on a new
  Transaction that Account MUST be OPEN. Edits follow
  [closed account rules](#editing).
* The lines MUST satisfy the [accounting equation](#accounting-equation).
* Amounts MAY be negative, for refunds, payoffs and corrections.
* A caller MUST NOT create a Transaction with source RECURRING. Only a
  [Recurring Rule](#recurring-rule) does.

### Limits
Rules:
* A Transaction MUST have at most 49 lines.
* A payee MUST be at most 256 characters, and a memo at most 4,096.
* A Transaction MUST have at most 20 tags, each at most 64 characters.

49 lines is far more than a real transaction needs. It keeps an edit that
moves every line to a different Account inside what one atomic write can
hold (see [Table](backend/table.md#writes)).

### Editing
Any field of an ACTIVE Transaction MAY be changed, including its date and
lines. Moving a line to a different Account during reconciliation is an
ordinary edit.

Rules:
* An edit MUST be validated as a whole, as if the Transaction were new,
  except for lines on CLOSED Accounts.
* The lines on CLOSED Accounts, as (Account, amount) pairs, MUST be the same
  after an edit as before. An edit MUST NOT add a line on a CLOSED Account,
  move a line onto or off one, remove one, or change one's amount.
* An edit MAY change the `cleared` flag of any line, including one on a CLOSED
  Account.
* An edit MUST apply the difference between the old and new lines to the
  Account balances, atomically with the edit.
* Every write MUST append to the Transaction's history: when, the request's
  creator, the version, and the whole Transaction after the write. The first
  entry is the Transaction as created.

A CLOSED Account's balance never changes, so an old Transaction that touches
one can still have its date, payee, memo, tags or other lines fixed, but not
its lines on that Account. Any past version can be read whole from the
history, with no diffing.

### Deleting a Transaction
Deleting a Transaction leaves a tombstone, so a caller dumping changes since
some time learns that it is gone.

Rules:
* Deleting MUST set the Status to DELETED, reverse its lines out of the
  Account balances atomically, and record the delete in its history. The
  history entry for a delete MUST NOT copy the Transaction, since nothing in
  it changed.
* Deleting a Transaction with a line on a CLOSED Account MUST fail, since it
  would change that Account's balance. Reopen the Account first.
* A DELETED Transaction MUST NOT appear in date listings or the review
  queue, and MUST NOT be edited.

### Review
`needs_review` marks a Transaction a person should look at: where the money
went is unknown or provisional.

Rules:
* `needs_review` MUST default to true for a Transaction from PLAID, or with a
  line on a top-level Account (e.g. "a credit card" before saying which).
  Otherwise it defaults to false.
* Any caller MAY set or clear it.
* The ACTIVE Transactions that need review MUST be enumerable by date.

### Listing
Rules:
* A Ledger's ACTIVE Transactions MUST be enumerable by date.
* Every entity in a Ledger, tombstones included, MUST be readable together
  with its update time, so a caller can dump everything changed since a
  given time. Dumps MUST be paged.

## Recurring Rule
A Recurring Rule creates the same Transaction on a schedule, such as a
paycheck every other Friday or the mortgage on the 1st.
A Recurring Rule:
* MUST belong to a Ledger
* MUST have an id (a UUIDv7 generated by DENAS) and a name (at most 128
  characters)
* MUST have a schedule: an RFC 5545 `RRULE`, a start date, and MAY have an
  end date or a count
* MUST have a template: the payee, memo, tags and lines of the Transactions
  it creates
* MUST have a [Status](#rule-status)
* MUST have a next date while ACTIVE or FAILED: the oldest occurrence not yet
  created
* MUST record the last error while FAILED

Rules:
* A template MUST be validated when the Rule is created, by the same rules as
  a [Transaction](#validation).
* A Rule's schedule and template MUST NOT change. Only its name MAY be
  edited, and its Status changes only as [below](#rule-status-lifecycle).
* Each occurrence MUST create exactly one Transaction, with source RECURRING
  and the Rule's id, dated the occurrence date.
* Occurrences that are due MUST be created oldest first, never skipped. A
  start date in the past is backfilled.
* Creating a Rule MUST create its due occurrences straight away, and say how
  many it created. If there are too many for one call, the rest are left for
  the daily job.
* A Transaction created while catching up for a caller (on creation or retry)
  MUST record that caller's creator. One created by the daily job MUST record
  `denas-recurring`.
* Amounts are fixed. A bill that varies month to month doesn't get a Rule.
* A Rule's Transactions are ordinary Transactions. Nothing that happens to
  the Rule changes or deletes them, and their Rule id always resolves.

To change a schedule or an amount, such as after a raise, end the Rule and
create a new one starting from its next date.

### Rule status
Each Status has one meaning:
* ACTIVE: creating Transactions on schedule.
* FAILED: DENAS couldn't create an occurrence, e.g. an Account in the
  template is closed. The occurrences it missed still happened, and are
  created once it is retried.
* ENDED: will never create another Transaction. The Rule stays as a record.

### Rule status lifecycle
Rules:
* A Rule MUST be created ACTIVE, unless its schedule has no occurrences on or
  after its start date, in which case it MUST be created ENDED.
* Only DENAS MAY move a Rule to FAILED, when an occurrence can't be created.
  It MUST record the error and MUST NOT advance past that occurrence.
* A FAILED Rule MAY be retried, which moves it to ACTIVE and creates its
  missed occurrences straight away, as on creation, with the same per-call
  limit. If an occurrence still can't be created, the Rule MUST go back to
  FAILED, and the retry MUST report the error.
* A Rule MUST become ENDED when its schedule has no more occurrences. A caller
  MAY end an ACTIVE or FAILED Rule at any time. Ending a FAILED Rule is how a
  caller gives up its missed occurrences.
* No occurrence MAY be created for a Rule that is not ACTIVE, even one that
  was due before it was ended.
* ENDED MUST be final. To start again, create a new Rule.
* A Rule MUST NOT be deleted on its own. It goes away only with its
  [Ledger](#deleting-a-ledger).

There is no pause. A Rule that shouldn't run for a while is ended, and a new
one is created when it should run again. To fix a FAILED Rule, either remove
the cause (e.g. reopen the Account) and retry it, or end it and create a new
Rule starting from its next date, which backfills the missed occurrences.
Keeping ended Rules means every Transaction's Rule id resolves, and an
incremental dump sees a Rule end the same way it sees any other update.

Dates are UTC: an occurrence is due once its date has begun in UTC. How the
daily job works is in [Recurring](backend/recurring.md).
