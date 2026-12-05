---
type: ComponentOverview
title: DENAS Backend Overview
description: Component overview of DENAS backend
generated: { by: agent:claude-opus-5-5, at: 2026-12-05T00:00:00Z }
---

# Backend overview
Repos:
* denas-base: data layer, source of truth
* denas-services: IaC + Lambda code

## denas-interface lambda
Main interface for people and agents, invoked through the Lambda `Invoke` API
by the CLI. It validates each request and applies it through denas-base.

## denas-recurring lambda
Runs once a day on a schedule and creates the transactions that recurring
rules have come due for. See [Recurring](recurring.md).

## Stores
One DynamoDB table holds every entity and is the source of truth. See
[Table](table.md). Point-in-time recovery is a per-environment setting in
denas-services' tfvars, on by default. See
[recovery](ledger-deletion.md#recovery) for what it can and can't do.

## Operator scripts
Operations that are deliberately not offered through denas-interface, run by
someone with direct access to the table. See
[Ledger deletion](ledger-deletion.md).
