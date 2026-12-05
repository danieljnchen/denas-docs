---
type: ComponentDetails
title: DENAS Recurring
description: How the daily job generates transactions from recurring rules
generated: { by: agent:claude-opus-5-5, at: 2026-12-05T00:00:00Z }
---

# Recurring
Occurrences of [Recurring Rules](../entities.md#recurring-rule) are created
in two places, by the same code in denas-base:

* `denas-recurring`, a Lambda that runs once a day on an EventBridge schedule
  and catches up every due Rule across every Ledger
* `denas-interface`, which catches up one Rule straight away when it is
  created or retried, so the caller learns at once what was created or what
  failed

## Finding due rules
ACTIVE Rules are indexed in `GSI1` under one partition, `RULESDUE`, sorted by
next date (see [Table](table.md#keys)). The daily job queries it for every
Rule whose next date is today (UTC) or earlier. FAILED and ENDED Rules aren't
in the index, so a FAILED Rule waits for a person to retry it.

## Exactly once
Each occurrence is one DynamoDB transaction: put the Transaction, update the
Account balances, and advance the Rule's next date. The write is conditional
on the Rule still being ACTIVE and its next date still being the occurrence
being created.

That condition is what makes each occurrence happen exactly once, even when
the daily job and the interface catch up the same Rule at once, and what
stops a Rule that was just ended from creating anything more. A refused write
applies nothing.

## Catching up
A Rule is caught up one occurrence at a time until its next date is in the
future. The interface stops after a fixed number per call and leaves the
rest to the daily job. The daily job stops before Lambda's 15-minute limit,
and the next run carries on. Since every occurrence advances the next date
as it is written, stopping never loses or repeats one.

## Failures
If an occurrence can't be created, for example because an Account in the
template is closed, the Rule becomes FAILED with the error recorded, and its
next date stays on that occurrence. Retrying it picks up from there.
