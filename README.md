# DENAS

DENAS (Double Entry Accounting System) is a double-entry ledger for
recording finances, backed by DynamoDB. It suits a household or a small
business. Money lives in accounts arranged in
a tree under five top-level types (Assets, Liabilities, Equity, Income and
Expenses). Every transaction moves money between at least two accounts and
must keep the books balanced, so the balance of every account is always
current and always adds up.

DENAS has no web UI. You use it through
[`denas-cli`](https://github.com/danieljnchen/denas-cli), which prints one
JSON document per command, so people and agents can drive it the same way.

> **Status:** pre-alpha. The architecture is being written down; nothing is
> implemented yet.

## Bring your own cloud

There is no hosted DENAS service. You deploy DENAS into your own AWS account,
so your financial data stays in a DynamoDB table you own, access is plain AWS
IAM, and you pay AWS directly. DENAS is fully serverless, so it costs close to
nothing when idle.

## Repositories

| Repo | What it is |
| --- | --- |
| [denas-docs](https://github.com/danieljnchen/denas-docs) | This repo: user docs and architecture docs |
| [denas-services](https://github.com/danieljnchen/denas-services) | OpenTofu infrastructure and Lambda code you deploy |
| [denas-cli](https://github.com/danieljnchen/denas-cli) | The `denas` command line |
| [denas-base](https://github.com/danieljnchen/denas-base) | Python data layer and source of truth for the data model |

## About this repo

This repo follows the [OKF format](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md).

### Content
* Architecture ([architecture/](architecture/)): how DENAS is built
  * Loosely follows the [C4 model](https://c4model.com/abstractions):
    * System: Highest level abstraction, analogous to "application" or "product"
    * Container: Sub-system that is part of the product. Examples: "CLI", "Backend"
    * Component: Logical groupings within a container. Example: a set of AWS Lambda functions
    * Code: Not tracked in this repo (code-level docs belong in the repos)
* User docs ([user_docs/](user_docs/)): how to use DENAS. Setup comes once
  there is something to deploy.

DENAS's design follows [PL8](https://github.com/danieljnchen/pl8-docs), a
lightweight issue tracker built the same way.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
