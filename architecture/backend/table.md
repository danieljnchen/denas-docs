---
type: ComponentDetails
title: DENAS Table
description: How DENAS entities are stored in DynamoDB
generated: { by: agent:claude-opus-5-5, at: 2026-12-09T00:00:00Z }
---

# Table
DENAS stores every entity in one DynamoDB table with string keys `PK` and
`SK`, and two sparse global secondary indexes: `GSI1`, shared by several row
types, and `GSI2`, the review queue. A row is in an index only while it has
that index's attributes.

## Keys
Everything in a Ledger shares one partition, `PK = LEDGER#<ledger_id>`. Sort
keys start with a three-digit group, so reading a partition returns each kind
of row together, Ledger first.

| Row | `SK` | `GSI1PK` / `GSI1SK` | `GSI2PK` / `GSI2SK` |
| --- | --- | --- | --- |
| Ledger | `100#INFO` | `LEDGERS` / `LEDGER#<ledger_id>` | |
| Account | `200#ACCOUNT#<account_id>` | | |
| Account name marker | `300#ACCOUNTNAME#<parent_id>#<name key>` | | |
| Recurring Rule | `400#RULE#<rule_id>` | while ACTIVE: `RULESDUE` / `NEXTDATE#<next_date>#LEDGER#<ledger_id>#RULE#<rule_id>` | |
| Transaction | `500#TXN#<txn_id>` | while ACTIVE: `LEDGERTXNDATE#<ledger_id>` / `TXNDATE#<txn_date>#TXN#<txn_id>` | while ACTIVE and `needs_review`: `LEDGERREVIEW#<ledger_id>` / `TXNDATE#<txn_date>#TXN#<txn_id>` |

Ids are UUIDv7. Dates in keys are `YYYY-MM-DD`, so they sort as strings.
Top-level Accounts use `ROOT` as their parent in name markers.

## Name markers
An Account row is keyed by id, so it can be renamed or moved without
rewriting anything that refers to it. Each name marker holds the id of the
Account with that name under that parent. Writing a marker only if it doesn't
exist is what keeps sibling names unique, and a path resolves one marker at a
time from `ROOT`. The name key is the name normalized (NFC) and case-folded,
so "Straße" and "STRASSE" collide.

Markers are an index of the live Accounts: each Account that isn't DELETED
has exactly one, under its parent at its name key. A rename, move or delete
removes the old marker outright, so markers are left out of dumps, and a
restore must rebuild them from the live Accounts (no restore tool exists
yet).

## Writes
Every write that touches more than one row is one DynamoDB transaction, which
is what "atomically" means in [Entities](../entities.md). A Transaction write
puts the Transaction and adds the change to each affected Account's balance
in the same DynamoDB transaction. Rules are enforced as conditions on those
writes, such as an Account being OPEN or a Transaction being at the version
that was read, not by reading first.

## History
A Transaction's history is stored on its own row as gzipped JSON. Each entry
records who made a write and the whole Transaction after it. A delete's entry
is the same, with status DELETED. Both indexes project all attributes, so
they copy it too, but listings leave it out; only `get_transaction` with
`history` returns it.

## Dumps
"Everything since X" reads the Ledger's partition and filters on
`updated_at`. A dump holds every row except Account
[name markers](#name-markers), which the same filter drops by their `type`
attribute, so they never leave DynamoDB. A restore must rebuild them from
the live Accounts. Tombstones keep deleted rows in the result. Dumps are
paged, and because filtering happens after the read, a page can be short or
empty before the last one.

## Accepted limits
These come from DynamoDB and Lambda. Each is far beyond what the
[scale](../overview.md#scale) DENAS is sized for needs.

| Limit | Where it comes from | Effect |
| --- | --- | --- |
| 100 items per transaction | DynamoDB | Caps the lines on a Transaction, since an edit touches the old and new lines' Accounts |
| 400 KB per item | DynamoDB | A Transaction edited thousands of times would be refused |
| 6 MB per response | Lambda | Dumps are paged |
| One partition per Ledger | Key design | Very busy Ledgers would be slower to dump |
