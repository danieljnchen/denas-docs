---
type: UserGuide
title: DENAS Usage
description: Use DENAS from the CLI and from agents
generated: { by: agent:claude-opus-5-5, at: 2026-12-09T00:00:00Z }
---

# Usage

This guide assumes DENAS is deployed into your AWS account and you can run
`denas ledger list`.

## Concepts

* **Ledger**: one complete set of books, in one currency. You choose its
  id: 1-64 characters from `[A-Za-z0-9_-]`, for example `home`. DENAS
  creates its five top-level Accounts with it.
* **Account**: a place amounts are recorded, such as a bank account, a card
  or a category of spending. Accounts form a tree under `Assets`,
  `Liabilities`, `Equity`, `Income` and `Expenses`, and you name one by its
  path, like `Expenses:Groceries:Costco`, or by its id. An Account is
  `OPEN`, `CLOSED` or `DELETED`.
* **Transaction**: one financial event, made of lines that each put an
  amount on an Account. DENAS generates its id. It must balance (see
  [Amounts](#amounts)).
* **Recurring Rule**: creates the same Transaction on a schedule. A Rule is
  `ACTIVE`, `FAILED` or `ENDED`. DENAS generates its id.
* **Creator**: a label naming who made something, which you set when you
  create it. DENAS records it and never checks it. On a Ledger, Account or
  Rule, `creator` is who created it and never changes. Only Transactions
  keep a history, and each entry records who made that write. Nothing
  records who later updated, closed, reopened, moved or deleted an Account,
  updated a Ledger, or renamed or ended a Rule.

The full rules are in [Entities](../architecture/entities.md).

## A quick tour

Set your environment, a default Ledger, and the creator to record on what
you write:

```bash
export DENAS_ENV=prod DENAS_LEDGER=home DENAS_CREATOR=alice
```

Create the Ledger, in US dollars shown with two decimals, and some Accounts:

```bash
denas ledger create home --name "Home" --description "Household books" \
  --currency USD --decimals 2
denas account create Assets:Checking
denas account create Liabilities:Visa
denas account create Expenses:Groceries
denas account create Expenses:Groceries:Costco
denas account create "Equity:Opening Balances"
```

Record the opening balance of the checking account, then a card purchase.
`--balance` adds a last line for whatever amount balances the Transaction:

```bash
denas txn add --date 2026-12-01 --line Assets:Checking=250000 \
  --balance "Equity:Opening Balances"
denas txn add --date 2026-12-03 --payee Costco \
  --line Expenses:Groceries:Costco=8000 --balance Liabilities:Visa
```

A purchase you only know went on "a card" goes on the top-level Account and
lands in the review queue:

```bash
denas txn add --date 2026-12-04 --line Expenses:Groceries=4500 --balance Liabilities
denas txn list --needs-review
denas txn update 0199f3a1-... --line Expenses:Groceries=4500 \
  --balance Liabilities:Visa --no-needs-review
```

Pay the card from checking on the 15th of every month:

```bash
denas rule create --name "Visa payment" --rrule "FREQ=MONTHLY;BYMONTHDAY=15" \
  --start 2026-12-15 --line Liabilities:Visa=-50000 --balance Assets:Checking
```

See where things stand. Each Account shows its own `balance` and its
`total`, which adds in everything beneath it:

```bash
denas account list
denas account get Expenses:Groceries
```

## Commands

Every command has `--help`, which lists its options and the rules it
enforces. Commands inside a Ledger take `--ledger LEDGER`, defaulting to
`DENAS_LEDGER`.

```
denas ledger create LEDGER_ID --name NAME --description TEXT
                              --currency CODE --decimals N
denas ledger get LEDGER_ID
denas ledger list
denas ledger update LEDGER_ID [--name NAME] [--description TEXT] [--if-version N]

denas account create PATH [--description TEXT]
denas account get ACCOUNT
denas account list [ACCOUNT] [--status STATUS]
denas account update ACCOUNT [--name NAME] [--description TEXT] [--if-version N]
denas account move ACCOUNT --parent ACCOUNT [--if-version N]
denas account close ACCOUNT [--if-version N]
denas account reopen ACCOUNT [--if-version N]
denas account delete ACCOUNT [--if-version N]

denas txn add [--date DATE] LINES [--cleared ACCOUNT]... [--payee TEXT]
              [--memo TEXT] [--tag TAG]... [--needs-review | --no-needs-review]
denas txn get TXN_ID [--history]
denas txn list [--from DATE] [--to DATE] [--needs-review] [--desc]
denas txn update TXN_ID [--date DATE] [LINES [--cleared ACCOUNT]...]
                 [--payee TEXT] [--memo TEXT] [--tag TAG]... [--no-tags]
                 [--needs-review | --no-needs-review] [--if-version N]
denas txn clear TXN_ID [--account ACCOUNT] [--undo] [--if-version N]
denas txn delete TXN_ID [--if-version N]

denas rule create --name NAME --rrule RRULE --start DATE [--end DATE | --count N]
                  LINES [--payee TEXT] [--memo TEXT] [--tag TAG]...
denas rule get RULE_ID
denas rule list [--status STATUS]
denas rule update RULE_ID --name NAME [--if-version N]
denas rule retry RULE_ID [--if-version N]
denas rule end RULE_ID [--if-version N]

denas dump [--since TIMESTAMP]

denas invoke OPERATION [--params JSON | --params-file PATH]
```

`LINES` is one or more `--line ACCOUNT=AMOUNT`, optionally followed by
`--balance ACCOUNT`, or else `--lines-file PATH`.

* **Accounts.** `ACCOUNT` is a path or an id. A path starts at a top-level
  Account and joins names with `:`, like `Expenses:Groceries:Costco`, and is
  matched without regard to case. Ids are UUIDs, and a path always starts with
  a top-level name, so the two can't be confused. Responses give both, except
  a [dump](#dumps).
  `account create` takes the full path of the new Account; its parent must
  already exist and be `OPEN`, and its type comes from the top-level Account.
* **Account tree.** `account list` returns every `OPEN` and `CLOSED` Account
  in the Ledger, or under `ACCOUNT`, in path order, each with its `balance`
  and `total`, in one page. `--status` narrows it to one status. `DELETED`
  Accounts are left out unless you ask for them with `include_deleted`
  through `denas invoke`; a dump always includes them.
* **Renaming and moving.** `account update --name` renames an Account in
  place and `account move` gives it a new parent of the same type. Its id is
  unchanged, so its Transactions and Rules follow it; only its path, and its
  descendants' paths, change.
* **Lines.** `--line ACCOUNT=AMOUNT` adds a line, splitting at the last `=`,
  and is repeated for each line. `--balance ACCOUNT` adds a last line with
  the amount that makes the Transaction balance. `--lines-file PATH` (or `-`
  for stdin) reads the lines as JSON instead,
  `[{"account": "...", "amount": 8000, "cleared": false}, ...]`; one line
  may leave out `amount`, and DENAS fills in the amount that balances the
  Transaction, as `--balance` does. Lines start uncleared.
  `--cleared ACCOUNT`, repeated as needed, writes the lines on `ACCOUNT` as
  cleared instead, e.g. when the bank already shows the charge; with
  `--lines-file`, set `cleared` on each line in the file. Neither applies to
  `rule create`: a Rule's occurrences always start uncleared, and a line
  marked `cleared` is refused.
* **Dates.** A date is `YYYY-MM-DD`. `txn add` defaults `--date` to today in
  your local time zone. `txn list` takes `--from` and `--to`, both inclusive,
  and lists oldest first unless you ask for `--desc`.
* **Updates.** `txn update` changes only what you pass. Lines given with
  `LINES` replace all the Transaction's lines; `--tag` replaces all its tags
  and `--no-tags` removes them; an empty `--payee ""` or `--memo ""` clears
  it. `account update`, `ledger update` and `rule update` work the same way
  for the fields they take. A Ledger's currency and decimals, and a Rule's
  schedule and lines, can't be changed.
* **Reconciling.** `txn clear` marks a Transaction's lines on `ACCOUNT` as
  cleared (the bank agrees with them), or all its lines without `--account`.
  `--undo` marks them uncleared again.
* **Review.** `txn list --needs-review` is the review queue, by date. A new
  Transaction needs review if it has a line on a top-level Account; set or
  clear the flag yourself with `--needs-review` or `--no-needs-review`.
  Editing a Transaction leaves the flag as it was unless you pass one.
* **History.** Every write to a Transaction is kept, with its creator and the
  whole Transaction after it. A delete is kept the same way: its entry is
  the whole Transaction with status `DELETED`. `txn get --history` includes
  it.
* **Recurring Rules.** `--rrule` is an RFC 5545 `RRULE` giving only the
  repeat pattern, such as `FREQ=WEEKLY;INTERVAL=2;BYDAY=FR` for every other
  Friday; the start and end have their own options. End the Rule with
  `--end DATE` (inclusive) or `--count N`, not both, or leave both off for
  an open-ended Rule. Each occurrence is a Transaction dated that day, with
  the Rule's lines, uncleared. `rule create` and `rule retry` create the
  occurrences already due straight away, at most 100 per call. They return
  the Rule; the ids of the Transactions they created, oldest first, in
  `txn_ids`; `more_due` when DENAS will create the rest in its next daily
  run; and `error` when an occurrence couldn't be created. To change a
  schedule or an amount, `rule end` the Rule and create a new one from its
  next date.
* **Creator.** Every command that writes needs a creator, except
  `ledger update`, `account close`, `reopen` and `delete`, `rule update` and
  `rule end`. Set `DENAS_CREATOR` once, or pass `--creator WHO`. Occurrences
  that a Rule creates on its daily run are recorded as `denas-recurring`.
  See [Concepts](#concepts) for what DENAS records about who wrote what.
* **Lists.** Every list returns `{"items": [...], "cursor": ...}`. Pass the
  cursor back with `--cursor` to get the next page, set the page size with
  `--limit` (1-100, default 50), or use `--all` to fetch every page. A
  `rule list --status` page can hold fewer than `--limit` items, even none,
  and still return a cursor; `--all` reads them all. [Dumps](#dumps) page
  differently.
* **Long text.** `--memo-file PATH` and `--description-file PATH` (or `-`
  for stdin) read text from a file, to avoid shell quoting problems.
* **Raw operations.** `denas invoke` sends any operation with JSON params.
  Every operation has a subcommand; use `invoke` for params no flag
  exposes, such as `include_deleted` on `list_accounts` or `source` on
  `create_transaction`, and for scripting.

### Amounts

Amounts are whole numbers of the Ledger's smallest unit, so with two
decimals `8000` is 80.00. They are in the Account's natural sign: positive
means the Account went up in the way its type usually goes up. A card
purchase is positive on both the expense and the card; paying the card off is
negative on both the card and the bank account. Every Transaction must
satisfy

    change in assets = change in equity + change in income
                       + change in liabilities - change in expenses

which is what `--balance` works out for you. See the
[overview](../architecture/overview.md#transactions) for worked examples.

### Rules to know

* A Transaction names at least two different Accounts, all `OPEN` when it is
  created, and no line has a zero amount.
* Closing an `Assets` or `Liabilities` Account needs a zero balance: a
  balance left on a closed bank account or card means a Transaction is
  missing. Income, expense and equity Accounts can be closed with any
  balance, since theirs are lifetime totals.
* An Account can't be closed while it has an open child, and nothing can be
  created, moved or reopened under a `CLOSED` Account.
* On a `CLOSED` Account, lines keep their Account and amount. You can still
  edit the rest of those Transactions, and clear their lines, but not delete
  them until the Account is reopened.
* An Account can be deleted only while it has no lines and no children.
  Otherwise close it. Deleting frees its name.
* Top-level Accounts can't be renamed, moved, closed or deleted.
* A Ledger can't be deleted from the CLI. An operator with access to the
  table does it; see [Ledger deletion](../architecture/backend/ledger-deletion.md).
* A Rule that can't create an occurrence, for example because an Account in
  its lines was closed, becomes `FAILED` and stops. `rule create` and
  `rule retry` report this in `error`. Nothing reports a failure in the
  daily run: check `denas rule list --status FAILED`. Fix the cause, then
  `rule retry` creates every occurrence it missed, or `rule end` gives them
  up. `ENDED` is final, and a Rule can't be deleted.
* Ending a Rule, or anything else that happens to it, never changes the
  Transactions it already created.

### Limits

| What | Limit |
| --- | --- |
| Lines per Transaction | 49 |
| Ledger, Account and Rule names | 128 characters. Account names can't contain `:` or `#`. |
| Payee | 256 characters |
| Memo | 4,096 characters |
| Ledger and Account descriptions | 4,096 characters |
| Tags | 20 per Transaction, 64 characters each |
| Creator | 256 characters |
| Occurrences created by one `rule create` or `rule retry` | 100; the daily run creates the rest |
| List page | 1-100 items, default 50 |
| Dump page | Up to 1 MB of rows, DynamoDB's page size; `--limit` 1-100 rows |

A Transaction edited thousands of times would eventually be refused, because
its history is kept with it. A delete also adds a full snapshot to the
history, so a Transaction that close to the limit can be refused on delete
as well as on edit.

### Concurrent edits

Each Ledger, Account, Transaction and Rule has a `version` that increases on
every write you make to it. To avoid overwriting someone else's change, pass
the version you last read:

```bash
denas txn update 0199f3a1-... --memo "..." --if-version 3
```

If it has changed since then, the write fails with
`DDBVersionConflictError` (exit 1), and you re-read and try again. Without
`--if-version`, DENAS applies your change to the latest version, retrying
for you if two writes collide, and never loses an update to a balance. If a
write keeps losing to other writes, even with a current `--if-version`, it
fails with `DDBTransactionConflictError` (exit 4): send it again unchanged.
Nothing was applied. An Account write can get this when its parent, an
ancestor or a sibling keeps changing. Only a stale `--if-version` gives
`DDBVersionConflictError`.

Balances are deliberately outside this. An Account's balance, and a Rule's
next date, change as Transactions are written without bumping the
`version`, so a purchase landing on an Account never makes your
`--if-version` rename of it fail.

### Dumps

`denas dump` returns everything in the Ledger, or with `--since TIMESTAMP`
(UTC, in the same form as `updated_at`) everything changed since then,
including tombstones for deleted Accounts and Transactions. The one thing a
dump leaves out is the Account name markers. They are an index of the live
Accounts' names; there is no restore tool yet, and a restore must rebuild
them from the live Accounts. A dump page
holds up to 1 MB of rows, DynamoDB's page size, unless you pass `--limit`.
The limit counts rows read before the filter leaves out older rows and the
name markers, so a page can be short or even empty while the cursor
is not null. Keep paging until the cursor is null; `--all` does that for
you. A dump returns items as they are stored, which name Accounts by id
only, not by path.

To keep a copy up to date, start each dump a little before the newest
`updated_at` you have, and keep the newest copy of each item by
`updated_at`. Overlapping like this means a write that lands while you dump
is never missed, at the cost of seeing some items twice.

## Output and exit codes

Every command prints exactly one JSON document to stdout, minified onto one
line. Add `--pretty` to indent it for reading.

```json
{"ok":true,"data":{"account_id":"0199f3a1-...","path":"Expenses:Groceries","balance":4500,"total":12500,...}}
{"ok":false,"error":{"type":"...","message":"..."}}
```

The exit code tells you what kind of failure happened and whether retrying
is safe:

| Exit | Meaning | What to do |
| --- | --- | --- |
| 0 | Success | |
| 1 | DENAS rejected the request, for example because an Account is missing or closed, a Transaction doesn't balance, or the `--if-version` you gave is stale | Fix the request. Retrying it unchanged won't help. |
| 2 | Nothing was sent, because the command line or the AWS setup was wrong: for example, an invalid option, a `--profile` that names no profile, no credentials or region, an expired SSO session, no permission to invoke the function, or a function name that doesn't exist | Fix the command or the AWS setup, then run it again. |
| 3 | No reliable answer, because of a network failure or a server fault | A write may or may not have been applied. Read before retrying. |
| 4 | A temporary conflict that DENAS already retried, such as a write that kept losing to other writes, even with a current `--if-version`. Nothing was applied. | Retry the same request. |

The CLI retries reads on transient errors. It never retries writes
automatically, because a write that timed out may already have been
applied. This matters most for `txn add`: retrying one that exited 3 can
record the Transaction twice, so list that date first.

## Using DENAS with agents

The CLI was designed for agents: output is always JSON, failures have a
stable `error.type`, and the exit code says whether a retry is safe. To give
an agent access to DENAS:

1. Give the agent AWS credentials with only `lambda:InvokeFunction` on your
   interface function. That is enough to use every command, and not enough to
   delete a Ledger.
2. Set `DENAS_ENV`, `DENAS_LEDGER` and `DENAS_CREATOR` in the agent's
   environment. Give each agent its own creator, and a Transaction's history
   tells you which agent wrote what.
3. Tell the agent to use `denas` and to read `denas --help` and
   `denas <command> <subcommand> --help` for details. For example:

   > Record our finances in DENAS with the `denas` CLI. Run `denas --help` to
   > learn the commands. Use `denas account list` to find the right Account
   > before recording a Transaction, and `--balance` for its last line. If
   > you aren't sure which Account something belongs on, use the top-level
   > Account so it lands in `denas txn list --needs-review` for a person.
