---
type: ComponentOverview
title: DENAS CLI Overview
description: Component overview of DENAS CLI
generated: { by: agent:claude-opus-5-5, at: 2026-12-05T00:00:00Z }
---

# CLI overview
One repo: denas-cli

## Purpose
Agent-friendly wrapper to invoke the denas-interface Lambda (see
[backend](../backend/overview.md)). It is the only way people and agents use
DENAS.

## Command surface
Subcommands are grouped by entity: `ledger`, `account`, `txn` and `rule`,
plus `dump` for reading everything changed since a given time. Each wraps
one interface operation. `denas invoke` sends any operation by name, so
nothing denas-interface exposes is unreachable and nothing the CLI exposes
bypasses it. Deleting a Ledger is not an interface operation (see
[Entities](../entities.md#deleting-a-ledger)), so the CLI has no command for
it. The reference is in the [user docs](../../user_docs/usage.md#commands).

## Paths and ids
Every command that names an Account takes either its path or its id, and
the interface resolves paths, so a path means the same thing to every
caller. Every response that names an Account gives both. Transactions and
Recurring Rules are named by id only.

## Client-side work
Two commands do more than wrap an operation:

* `dump --all` and every `list --all` follow cursors and print the pages as
  one document, because one interface response is capped in size (see
  [Table](../backend/table.md#accepted-limits)).
* `verify` reads a whole dump and checks it: every ACTIVE Transaction
  balances, and every Account's balance is the sum of its lines. It writes
  nothing, so it can run anywhere and needs no backend support.

## Output contract
One JSON document per command on stdout, and an exit code saying whether a
retry is safe: reads are retried on transient faults, writes never are, since
a write that timed out may already have been applied. The codes are in the
[user docs](../../user_docs/usage.md#output-and-exit-codes).
