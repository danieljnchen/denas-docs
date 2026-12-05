---
type: ComponentDetails
title: DENAS Recurring
description: How the daily job generates transactions from recurring rules
generated: { by: agent:claude-opus-5-5, at: 2026-12-05T00:00:00Z }
---

# Recurring
Occurrences of [Recurring Rules](../entities.md#recurring-rule) are created
in two places, by the same catch-up code in denas-base:

* the `denas-recurring` Lambda, which runs once a day on an EventBridge
  schedule and catches up every due Rule across every Ledger in the table
* `denas-interface`, which catches up one Rule straight away when it is
  created or retried, so the caller learns at once what was created or what
  failed

## Finding due rules
ACTIVE Rules are indexed in `GSI1` under one constant partition, `RULESDUE`,
sorted by next date (see [Table](table.md#keys)). The job queries it for
every Rule whose next date is on or before today's UTC date. FAILED and ENDED
Rules have no `GSI1` attributes, so they never appear. A FAILED Rule waits
for a person to retry it, not for the next run.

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

Catching up a Rule loops until its next date is after today, so a start date
in the past and missed days are both backfilled.

* The daily job has a generous timeout, so it finishes each Rule.
* The interface stops after 100 occurrences per call, to stay inside its own
  timeout, and reports how many it created. The daily job finishes the rest.
  Nothing is lost by stopping, since each occurrence advances `next_date` as
  it is written.

The interface and the daily job may catch up the same Rule at the same time.
The `next_date` condition makes that safe: whichever writes an occurrence
second is refused.

## Failures
If an occurrence can't be written for a reason retrying won't fix, such as a
closed Account in the template, the Rule is set to FAILED with `last_error`,
and `next_date` stays on that occurrence. Setting FAILED removes the Rule's
`GSI1` attributes. Retrying it through the interface sets it back to ACTIVE,
clears `last_error`, and catches up from that occurrence.
