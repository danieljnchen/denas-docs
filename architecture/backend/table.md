---
type: ComponentDetails
title: DENAS Table
description: How DENAS entities are stored in DynamoDB
generated: { by: agent:claude-opus-5-5, at: 2026-12-05T00:00:00Z }
---

# Table
DENAS stores every entity in one DynamoDB table with string keys `PK` and
`SK`, and two global secondary indexes: `GSI1` (`GSI1PK`/`GSI1SK`), shared by
several row types, and `GSI2` (`GSI2PK`/`GSI2SK`), the review queue. Both
indexes are sparse: a row is in an index only while it has that index's
attributes. Neither index projects a Transaction's `history`, so listings
never carry it.

Every row carries `type`, `type_version`, `created_at`, `updated_at`,
`version` and `creator` (see [common fields](../entities.md#common-fields)).

## Keys
Everything in a Ledger shares one partition, `PK = LEDGER#<ledger_id>`. Sort
keys start with a three-digit group, so reading a whole partition returns the
Ledger first and then each kind of row together, in a fixed order.

| Row | `SK` | `GSI1PK` / `GSI1SK` | `GSI2PK` / `GSI2SK` |
| --- | --- | --- | --- |
| Ledger | `100#INFO` | `LEDGERS` / `LEDGER#<ledger_id>` | |
| Account | `200#ACCOUNT#<account_id>` | | |
| Account name marker | `300#ACCOUNTNAME#<parent_id>#<lowercased name>` | | |
| Recurring Rule | `400#RULE#<rule_id>` | while ACTIVE: `RULESDUE` / `NEXTDATE#<next_date>#LEDGER#<ledger_id>#RULE#<rule_id>` | |
| Transaction | `500#TXN#<txn_id>` | while ACTIVE: `LEDGERTXNDATE#<ledger_id>` / `TXNDATE#<txn_date>#TXN#<txn_id>` | while ACTIVE and `needs_review`: `LEDGERREVIEW#<ledger_id>` / `TXNDATE#<txn_date>#TXN#<txn_id>` |

Top-level Accounts use `ROOT` as their `parent_id` in name markers. Dates in
keys are ISO 8601 (`YYYY-MM-DD`), so they sort as strings. Tombstoned Accounts
and Transactions keep their rows; a DELETED Account has no name marker.

## Writes
Every write that touches more than one row is a single DynamoDB transaction,
which is what "atomically" means in [Entities](../entities.md). Every update
to a parent Account below is also conditional on the parent existing, so a
write can't recreate a row a concurrent write deleted.

* **Ledger create:** the Ledger, its five top-level Accounts and their name
  markers, each conditional on not existing.
* **Account create:** the Account, its name marker (conditional on not
  existing), and its parent's `num_children` and `num_open_children`
  (conditional on the parent being OPEN).
* **Account rename:** the Account, the new marker (conditional on not
  existing) and the old marker's delete.
* **Account move:** as a rename, plus both parents' counters (the new one
  conditional on being OPEN), plus a condition check on each ancestor of the
  new parent that its `parent_id` is still the one read. DENAS reads that
  chain first and refuses the move if the Account is in it. The condition
  checks make two crossing moves conflict, so they can't form a loop.
* **Account close or reopen:** the Account's Status, and its parent's
  `num_open_children`. Closing is conditional on `num_open_children = 0`, and
  for ASSET and LIABILITY on `balance = 0`. Reopening is conditional on the
  parent being OPEN.
* **Account delete:** the Account's Status to DELETED, conditional on
  `num_lines = 0` and `num_children = 0`, its marker's delete, and its
  parent's `num_children` (and `num_open_children`, if it was OPEN).
* **Transaction create, edit or delete:** the Transaction row, conditional
  on not existing (create) or on the `version` that was read (edit, delete),
  plus one update per Account whose lines change. Lines on the same Account
  are merged into one update, since a DynamoDB transaction can't touch an item
  twice. Each update applies the change to `balance` and `num_lines` with
  `ADD`, and is conditional on the Account being OPEN. An Account whose lines
  are all unchanged gets no update, which is what lets an edit keep a line on
  a CLOSED Account.

DynamoDB caps a transaction at 100 items. An edit touches at most 49 old and
49 new Accounts plus the Transaction row, 99 items, which is why a
Transaction is limited to 49 lines.

If the Transaction row's condition fails because it changed since it was
read, DENAS re-reads it with a strongly consistent read, recomputes the
difference and writes again, unless the caller named a version (see
[consistency](../entities.md#consistency)).

## Reads
Reads are eventually consistent, DynamoDB's default, except:

* Path resolution reads each name marker, and a move reads the new parent's
  ancestors, with strongly consistent `GetItem`s, so a rename or move that
  has just succeeded is always seen.
* A retry after a failed condition re-reads with a strongly consistent read,
  so it doesn't repeat the same doomed write.

Queries on `GSI1` and `GSI2` can only be eventually consistent. Writes don't
rely on them.

## Name markers
An Account row is keyed by id, so its name can change without rewriting
anything that references it. Name markers make names unique and resolvable:
each holds the `account_id` of the Account with that name under that parent.

A path resolves one level at a time from `ROOT`, with a strongly consistent
read of each marker. Markers are swapped in the same write that renames or moves an
Account, so a name is never briefly unclaimed or claimed twice.

## History
A Transaction's history is stored on its own row as gzipped JSON: a list of
`{at, creator, version, transaction}`, where `transaction` is the whole
Transaction after that write. A delete's entry has no `transaction`. There is
no separate change log.

DynamoDB limits an item to 400 KB, so a Transaction written thousands of
times would eventually be refused, and could then be neither edited nor
deleted. This is accepted: history is small and compresses well, so it costs
only a Transaction edited far more than any real one is.

## Dumps
"Everything since X" is a query of the Ledger's partition, filtered on
`updated_at`. Tombstones keep deleted Accounts and Transactions in that
result. At the [scale](../overview.md#scale) DENAS is sized for, reading the
whole partition is cheap. An `updated_at` index could be added later.

* **Paging:** a Lambda response is at most 6 MB, so dumps are paged, one
  DynamoDB query page per call. `history` stays gzipped in the response,
  which keeps a page well under the limit.
* **Overlap:** `updated_at` is stamped before a write commits, so a write
  stamped just before a dump began can commit just after it. A caller asks
  for changes since a little before its last dump, and keeps the newest copy
  of each row by `updated_at`.
