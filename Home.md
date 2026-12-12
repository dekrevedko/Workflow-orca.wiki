Welcome to the Workflow-orca wiki!

**Start a workflow → coordinate work → operate the host**

Choose a path by what your application needs to survive. The examples run from a source checkout with the [.NET SDK selected by the repo](https://github.com/dekrevedko/Workflow-orca/blob/71d8ba9b512a8496970ec5e80a6a7edd2a7e5618/global.json). To consume published packages, follow the [installation guide](https://github.com/dekrevedko/Workflow-orca/blob/71d8ba9b512a8496970ec5e80a6a7edd2a7e5618/README.md#use-in-another-project).

| I want to… | Start here | Check your result |
| --- | --- | --- |
| Run a workflow inside an application | [First workflow](https://github.com/dekrevedko/Workflow-orca/wiki/Quickstart) | Input `41` becomes `42` |
| Coordinate parallel work | [Structured execution](https://github.com/dekrevedko/Workflow-orca/wiki/Examples#structured-execution) | The fan-out preserves input order and returns `[30, 10, 20]` |
| Connect typed workflows in a graph | [Two-node DAG](https://github.com/dekrevedko/Workflow-orca/wiki/Examples#durable-dag) | The dependent node returns `42` |
| Persist work across worker restarts | [Durable worker guide](https://github.com/dekrevedko/Workflow-orca/wiki/Durable-workflows) | First run the approval example, then configure a persistent provider |
| Track down a stuck wait or duplicate delivery | [Troubleshooting](https://github.com/dekrevedko/Workflow-orca/wiki/Troubleshooting) | Identify the instance, owner and committed outcome |
| Review the evidence for a deployment | [Verification guide](https://github.com/dekrevedko/Workflow-orca/wiki/Verification) | Match the claim to the tested platform, revision and limits |

## Choose a deployment

- **Ephemeral** keeps work in the host process. Plan for [shutdown and dependency lifetime](https://github.com/dekrevedko/Workflow-orca/blob/71d8ba9b512a8496970ec5e80a6a7edd2a7e5618/docs/ephemeral-engine-developer-guide.md#shutdown-drain-recipes).
- **Durable** persists workflow progress. PostgreSQL 17 is the initial 1.0 target. Keep database-backed recovery testing separate from the in-memory examples. [Storage tiers](https://github.com/dekrevedko/Workflow-orca/blob/71d8ba9b512a8496970ec5e80a6a7edd2a7e5618/docs/production-readiness.md#durable-storage-support)
- **Typed DAG** adds dependency tracking to a durable host. Use it when nodes need independent workflow identities and observable results. [DAG observer limits](https://github.com/dekrevedko/Workflow-orca/blob/71d8ba9b512a8496970ec5e80a6a7edd2a7e5618/docs/production-readiness.md#dag-observer-envelope)

## Follow the release

See the [published package record](https://github.com/dekrevedko/Workflow-orca/blob/71d8ba9b512a8496970ec5e80a6a7edd2a7e5618/docs/github-publishing-status.md), [RC1 progress](https://github.com/dekrevedko/Workflow-orca/blob/71d8ba9b512a8496970ec5e80a6a7edd2a7e5618/README.md#road-to-rc1) and [1.0 acceptance checklist](https://github.com/dekrevedko/Workflow-orca/blob/71d8ba9b512a8496970ec5e80a6a7edd2a7e5618/docs/v1-acceptance-checklist.md). The wiki follows the source tree. For behavior at a particular release, use that tag's documentation.

[Documentation map](https://github.com/dekrevedko/Workflow-orca/blob/71d8ba9b512a8496970ec5e80a6a7edd2a7e5618/docs/README.md) · [Examples](https://github.com/dekrevedko/Workflow-orca/wiki/Examples) · [Troubleshooting](https://github.com/dekrevedko/Workflow-orca/wiki/Troubleshooting) · [Verification](https://github.com/dekrevedko/Workflow-orca/wiki/Verification)
