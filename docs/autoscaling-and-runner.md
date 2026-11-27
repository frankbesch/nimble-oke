# GPU node autoscaling and how the runner ends

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/autoscale-dark.svg"/><img width="400" align="top" src="diagrams/autoscale-light.svg" alt="Chart: the GPU node pool goes from 0 nodes to 1 and back to 0, with the measured scale-up and scale-down times."/></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="diagrams/runner-ends-dark.svg"/><img width="400" align="top" src="diagrams/runner-ends-light.svg" alt="Workflow: preflight, arm the watchdog, run the steps, tear down, then exit 0 when the deletes are confirmed; otherwise exit non-zero with the watchdog still armed."/></picture></p>

<details><summary>Text version of the diagrams</summary>

The GPU node pool starts at 0 nodes. The NIM pod goes Pending and asks for one GPU. The GPU node is Ready 385 s later. NIM serves 5 of 5 requests, then replicas are set to 0. The pool is back at 0 nodes 312 s after that.

Preflight checks that the step timeouts fit the watchdog limit. The watchdog is armed in its own session before anything billable exists. The steps run, each with a hard timeout. Teardown runs from a trap on every exit and is retried until the deletes are confirmed; the runner then exits 0 with the cluster deleted. If the runner dies or the time limit passes, the watchdog runs teardown. If teardown cannot be confirmed, the runner exits non-zero, prints the `oci` delete commands, and leaves the watchdog armed.

</details>

`--autoscale` creates the GPU node pool with no nodes and installs Oracle's
Cluster Autoscaler add-on on the system node. The pending NIM pod triggers
one GPU node. After the benchmark, the runner scales NIM to zero replicas and
waits for the autoscaler to remove the node.

The autoscaler needs a dynamic group and a policy in your tenancy. Oracle
documents the six statements. The setup script prints them, checks for them,
or creates them after a typed confirmation.

```bash
# Print the six statements.
scripts/setup-autoscaler-iam.sh --print

# Check whether they exist.
scripts/setup-autoscaler-iam.sh --check
```

<!-- separate: --apply writes to your tenancy -->
If the check reports them missing, create them. The script asks for a typed
confirmation first.

```bash
scripts/setup-autoscaler-iam.sh --apply
```

<!-- separate: the free preflight comes before a run that bills -->
Run the free preflight for the autoscale mode:

```bash
scripts/run_measured.sh --autoscale \
  --preflight-only /tmp/preflight
```

<!-- separate: the run bills -->
Start the autoscale run, which bills:

```bash
scripts/run_measured.sh --autoscale \
  --key-file ~/.ngc-key \
  docs/runs/2026-10-01-autoscale
```

The receipt records the seconds from pod Pending to GPU node Ready, the
seconds from zero replicas to no GPU node, the autoscaler timers, GPU-node
minutes, and a line `autoscale result: 0→1→0 PASS` or `FAIL` with the reason.

Scope: one GPU node, measured once. `MAX_GPU_NODES` above 1 is refused.
Oracle's documentation does not state that a node pool can scale up from zero
nodes. [Run 2](runs/2026-10-01-run-2-autoscale.md) shows that it does,
with add-on 1.34.3.

## How the runner ends

The runner is built to end with the cluster deleted:

- A trap runs teardown on success, failure, Ctrl-C, `TERM`, and `HUP`, and retries it until the deletes are confirmed.
- Each step has a hard timeout. Preflight refuses to start if the watchdog limit is shorter than the step timeouts combined.
- A watchdog runs in its own session, outside the terminal's process tree.
  It starts before anything billable exists. It takes over teardown if the
  runner dies, and at a time limit.
- If teardown cannot be confirmed, the runner exits non-zero, leaves the
  watchdog armed, and prints the `oci` commands to delete by hand.
- The NGC key never appears in the logs or in process arguments.

The runner's behaviour is tested with stubs in [tests/](../tests/). Those tests
make no cloud call.

## Run it (moved from the README)

Set the variables from the [README quick start](../README.md#quick-start) first.

Pick one run; each bills once. Fixed pool, with `OCI_COMPARTMENT_ID`
exported as in the quick start:

```bash
scripts/run_measured.sh \
  --key-file ~/.ngc-key \
  docs/runs/2026-10-01-fixed
```

<!-- separate: a second run bills again -->
Or autoscale, after the one-time IAM setup in
[autoscaling and the runner](docs/autoscaling-and-runner.md):

```bash
scripts/run_measured.sh --autoscale \
  --key-file ~/.ngc-key \
  docs/runs/2026-10-01-autoscale
```

The key file must have mode 600 or 400. The output directory must be new or
empty.

The runner ends with the cluster deleted, or exits non-zero with the
watchdog still armed; the receipt records every phase. Details, scope, and
the IAM setup: [docs/autoscaling-and-runner.md](docs/autoscaling-and-runner.md).
