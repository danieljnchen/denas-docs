---
type: ComponentDetails
title: DENAS Recurring
description: How the daily job generates transactions from recurring rules
generated: { by: agent:claude-opus-5-5, at: 2026-12-03T00:00:00Z }
---

# Recurring
The `denas-recurring` Lambda runs once a day on an EventBridge schedule and
creates the Transactions that [Recurring Rules](../entities.md#recurring-rule)
have come due for, across every Ledger in the table.

## Finding due rules
ACTIVE Rules are indexed in `GSI1` under one constant partition, `RULESDUE`,
sorted by next date (see [Table](table.md#keys)). The job queries it for
every Rule whose next date is on or before today's UTC date. PAUSED and ENDED
Rules have no `GSI1` attributes, so they never appear.

One constant partition is fine at the [scale](../overview.md#scale) DENAS is
sized for, even across many Ledgers. If the job ever lagged, the partition key
would be sharded.

## Generating an occurrence
Each occurrence is one DynamoDB transaction that:

* puts the Transaction (source RECURRING, the Rule's id, dated the
  occurrence date), validated like any other,
* applies its lines to the Account balances, and
* advances the Rule's `next_date` to the following occurrence, or marks the
  Rule ENDED, conditional on `next_date` still equalling the occurrence date
  being generated.

That condition is what makes generation exactly-once. A retried or
overlapping run finds `next_date` already advanced, and its write is refused
with nothing applied.

The job loops on a Rule until its next date is after today, so missed days
are caught up. It has a generous timeout for that reason.

## Failures
If an occurrence can't be written for a reason retrying won't fix, such as a
closed Account in the template, the job sets the Rule to PAUSED with
`last_error`, in place of advancing it. The occurrence is not skipped:
resuming the Rule generates it.
