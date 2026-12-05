---
type: ComponentDetails
title: DENAS Ledger Deletion
description: How an operator deletes a ledger and everything in it
generated: { by: agent:claude-opus-5-5, at: 2026-12-05T00:00:00Z }
---

# Ledger deletion
Deleting a Ledger is an operator task, not an interface operation (see
[Entities](../entities.md#deleting-a-ledger)). `delete_ledger()` in
denas-base does the work. denas-interface never calls it. A script in
denas-services runs it against a deployed table, with the operator's own AWS
credentials.

## Who can run it
The script needs DynamoDB read and delete access on the table. Invoking
denas-interface needs only `lambda:InvokeFunction`, so ordinary users and
agents can't delete a Ledger. Nothing in DENAS enforces this beyond IAM.

## Order
A Ledger is one partition (see [Table](table.md#keys)). It's usually far more
than the 100 items one DynamoDB transaction can hold, so the delete runs in
batches, by sort key group:

1. Recurring Rules (`400#`), so the daily job can't create a Transaction
   while the delete runs
2. Transactions (`500#`)
3. Account name markers (`300#`)
4. Accounts (`200#`)
5. The Ledger itself (`100#INFO`), last

Because the Ledger row goes last, an interrupted delete leaves the Ledger
listed and its id taken. Running the script again picks up what's left and
finishes.

## Recovery
The table has point-in-time recovery (see [overview](overview.md#stores)). A
Ledger deleted by mistake can be recovered by restoring the table to a point
before the delete, which restores into a new table.
