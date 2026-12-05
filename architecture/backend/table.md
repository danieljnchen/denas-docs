---
type: ComponentDetails
title: DENAS Table
description: How DENAS entities are stored in DynamoDB
generated: { by: agent:claude-opus-5-5, at: 2026-12-03T00:00:00Z }
---

# Table
DENAS stores every entity in one DynamoDB table with string keys `PK` and
`SK`, and two global secondary indexes: `GSI1` (`GSI1PK`/`GSI1SK`), shared by
several row types, and `GSI2` (`GSI2PK`/`GSI2SK`), the review queue. Both
indexes are sparse: a row is in an index only while it has that index's
attributes.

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
keys are ISO 8601 (`YYYY-MM-DD`), so they sort as strings.

## Writes
Every write that touches more than one row is a single DynamoDB transaction,
which is what "atomically" means in [Entities](../entities.md). In
particular:

* **Ledger create:** the Ledger, its five top-level Accounts and their name
  markers, each conditional on not existing.
* **Account create, rename or move:** the Account and its new name marker
  (conditional on not existing), the old marker's delete, and the parents'
  `num_children`.
* **Transaction create, edit or delete:** the Transaction row, plus one
  update per Account whose balance or `num_lines` changes, each conditional on
  the Account existing in this Ledger (and being OPEN, if a line names it).

DynamoDB caps a transaction at 100 items, which caps how many distinct
Accounts one Transaction edit can touch (old and new lines together). This is
accepted: it costs only a Transaction that spreads across nearly 100
Accounts.

## Reads
Reads are eventually consistent, DynamoDB's default. Queries on `GSI1` and
`GSI2` can only be. Writes don't rely on what was read (see
[consistency](../entities.md#consistency)): the conditions above check every
rule at write time. A strongly consistent read of the table can be added to a
single operation later if one turns out to need it.

## Name markers
An Account row is keyed by id, so its name can change without rewriting
anything that references it. Name markers make names unique and resolvable:
each holds the `account_id` of the Account with that name under that parent.

A path resolves one level at a time from `ROOT`, with a direct read of each
marker. Markers are swapped in the same write that renames or moves an
Account, so a name is never briefly unclaimed or claimed twice.

## History
A Transaction's edit history is stored on its own row as gzipped JSON:
a list of `{at, creator, version, before, after}`. There is no separate
change log.

DynamoDB limits an item to 400 KB, so a Transaction edited many hundreds of
times would eventually be refused. This is accepted: it costs only a
Transaction edited far more than any real one is.

## Dumps
"Everything since X" is a query of the Ledger's partition, filtered on
`updated_at`. Tombstones keep deleted Transactions in that result. At the
[scale](../overview.md#scale) DENAS is sized for, reading the whole partition
is cheap. An `updated_at` index can be added later without migration.
