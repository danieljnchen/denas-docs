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

Before step 5, the script re-reads the partition with a strongly consistent
query and repeats steps 1 to 4 until only the Ledger row is left. That catches
a row written into a group the delete had already passed, as long as writes
have stopped.

Because the Ledger row goes last, an interrupted delete leaves the Ledger
listed and its id taken. Running the script again picks up what's left and
finishes.

## Recovery
Where point-in-time recovery is on (see [overview](overview.md#stores)), a
Ledger deleted by mistake can be recovered, with two limits:

* **It restores a whole table, into a new table.** Pointing DENAS at the
  restored table would roll back every other Ledger too. Instead, copy the
  deleted Ledger's partition from the restored table back into the live one,
  then delete the restored table.
* **It only reaches back 35 days at most,** or less if the retention period
  is set shorter.

Where point-in-time recovery is off, a deleted Ledger can't be recovered.
