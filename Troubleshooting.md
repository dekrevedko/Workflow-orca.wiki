[Wiki home](https://github.com/dekrevedko/Workflow-orca/wiki/Home) · [Durable guide](https://github.com/dekrevedko/Workflow-orca/wiki/Durable-workflows) · [Verification](https://github.com/dekrevedko/Workflow-orca/wiki/Verification)

First record the engine mode, provider, host version, workflow definition and version, instance ID, and the last observed result. For a DAG, include the run and node IDs. Keep payloads and credentials out of diagnostic reports.

### My event arrived but the step did not resume

Check that the event belongs to the expected instance and active wait. Compare its identity with prior deliveries. Acceptance and consumption are separate steps. An accepted event can still be waiting for execution. A timeout may have won the race.

- For an ephemeral instance, confirm that the process holding the wait is still alive and receiving the event. Check [event ingress](https://github.com/dekrevedko/Workflow-orca/blob/71d8ba9b512a8496970ec5e80a6a7edd2a7e5618/docs/ephemeral-engine-developer-guide.md#waits-and-external-event-ingress).
- For durable execution, confirm that a worker using the same store is running. An ingress-only process can persist an event without executing a continuation. Check the [worker and callback roles](https://github.com/dekrevedko/Workflow-orca/wiki/Durable-workflows#build-the-worker-and-callback-roles).

### A step ran twice after a restart

Compare the committed history with the external side effect. A worker can perform an effect and lose its lease before recording completion. Use a stable business identifier when calling an idempotent destination and reconcile the destination's record before repeating an ambiguous action. [Delivery guarantees](https://github.com/dekrevedko/Workflow-orca/blob/71d8ba9b512a8496970ec5e80a6a7edd2a7e5618/docs/production-readiness.md#delivery-guarantees)

### A resource stayed busy after a timeout

A deadline can expire while the underlying operation still owns capacity. Check physical settlement and quarantine state before making capacity available. To see how a workflow can release a ticket before waiting for approval, run the [two-order example](https://github.com/dekrevedko/Workflow-orca/wiki/Durable-workflows#run-the-approval-sample).

### Shutdown returned `Incomplete`

Keep the dependency owner alive until the remaining work settles. A timed-out stop observation does not establish that callbacks have stopped using services. Choose the [drain recipe](https://github.com/dekrevedko/Workflow-orca/blob/71d8ba9b512a8496970ec5e80a6a7edd2a7e5618/docs/ephemeral-engine-developer-guide.md#shutdown-drain-recipes) that matches your host.

### A DAG result is missing

Check the run status, the exact node key and the output availability result. A caller's wait can end before the run finishes. Compare the lookup with the [DAG example](https://github.com/dekrevedko/Workflow-orca/blob/71d8ba9b512a8496970ec5e80a6a7edd2a7e5618/samples/OrcaCore.Examples/DagExample.cs) before starting another run.
