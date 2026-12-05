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
Rules have no `GSI1` attributes, so they never appear, and a FAILED Rule
waits for a person to retry it.

The index is eventually consistent, so the job may see a Rule that has just
ended or advanced. That's harmless: the write below re-checks both.

One constant partition is fine at the [scale](../overview.md#scale) DENAS is
sized for, even across many Ledgers. If the job ever lagged, the partition key
would be sharded.

## Generating an occurrence
Each occurrence is one DynamoDB transaction that:

* puts the Transaction, as [Entities](../entities.md#recurring-rule) says,
  validated like any other,
* applies its lines to the Account balances, as any Transaction create does
  (see [Table](table.md#writes)), and
* advances the Rule's `next_date` to the following occurrence, or makes the
  Rule ENDED, conditional on the Rule still being ACTIVE and its `next_date`
  still equalling the occurrence date being generated.

That condition is what makes generation exactly-once, and what stops a Rule
ended mid-run from creating anything more. A retried or overlapping run, or
one racing an end, has its write refused with nothing applied. It then
re-reads the Rule with a strongly consistent read and carries on from there,
or stops.

Making a Rule ENDED or FAILED removes its `GSI1` attributes. ENDED also
removes `next_date`. Since a Rule's schedule and template never change, an
occurrence never uses an out-of-date template.

## Catching up
Catching up a Rule loops until its next date is after today, so a start date
in the past and missed days are both backfilled.

* The interface stops after 100 occurrences per call, to stay inside its own
  timeout, and reports how many it created.
* The daily job runs until it has caught up every due Rule or reaches the
  Lambda's 15-minute limit. Either way it stops cleanly, since each
  occurrence advances `next_date` as it is written, and the next run carries
  on. A Rule backfilled from years back may take more than one run.

The interface and the daily job may catch up the same Rule at the same time.
The condition above makes that safe: whichever writes an occurrence second is
refused.

## Failures
If an occurrence can't be written for a reason retrying won't fix, such as a
closed Account in the template, the Rule is set to FAILED with `last_error`,
and `next_date` stays on that occurrence. Retrying it through the interface
sets it back to ACTIVE, restores its `GSI1` attributes, clears `last_error`,
and catches up from that occurrence.
