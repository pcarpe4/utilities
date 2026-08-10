# unmanaged-operators

Tooling to find operators running on an OpenShift cluster that were **not**
installed via OperatorHub and are **not** managed by OLM (Operator Lifecycle
Manager).

## Why

On OpenShift, operators installed through OperatorHub leave a clear trail:
a `Subscription`, an `InstallPlan`, and a `ClusterServiceVersion` (CSV) that
owns the operator's Deployment. Operators installed any other way — `helm
install`, `oc apply` of upstream manifests, Argo CD, Flux — leave none of
that, so they're invisible to the OperatorHub/OLM views in the console.
This folder finds them.

## What it detects

`find-unmanaged-operators.sh` reports two distinct categories:

1. **Fully unmanaged operators** (main CSV report to stdout): operator-like
   Deployments/StatefulSets with no OLM ownership at all, along with a guess
   at how each was installed and which CRDs it appears to manage.
2. **OLM-managed but not from OperatorHub** (stderr summary): CSVs present on
   the cluster with no corresponding `Subscription`. OLM is running these,
   but they were applied directly (e.g. `oc apply` of a CSV bundle) rather
   than installed through OperatorHub.

## How detection works

- **CRD inventory**: every CRD on the cluster is compared against the CRDs
  owned by installed CSVs; built-in platform groups (`*.openshift.io`,
  `*.k8s.io`, etc.) are filtered out. What remains are CRDs that arrived
  outside OLM.
- **Workload heuristic**: Deployments/StatefulSets not owned by a CSV (no
  `ClusterServiceVersion` ownerReference, no `olm.owner` label) whose name
  contains `operator`/`controller`/`manager`, or whose container args look
  like controller-runtime (`--leader-elect`, `--metrics-bind`,
  `--health-probe`).
- **Install-method guess**: Helm labels/annotations
  (`app.kubernetes.io/managed-by: Helm`, `meta.helm.sh/release-name`), Flux
  kustomize labels, and Argo CD instance labels.
- **CRD attribution**: the workload's ServiceAccount RBAC is walked
  (RoleBindings/ClusterRoleBindings → Roles/ClusterRoles) to find which
  non-OLM CRD API groups it has permissions on.
- **Subscription cross-check**: CSVs (excluding `olm.copiedFrom` copies) are
  matched against every Subscription's `installedCSV`/`currentCSV`; CSVs
  with no match were not installed via OperatorHub.

## Requirements

- `oc`, logged in to the target cluster with cluster-wide read access
  (CRDs, CSVs, Subscriptions, workloads, RBAC)
- `jq`
- `helm` (optional — adds a release listing to the summary for
  cross-referencing)

## Usage

```bash
./find-unmanaged-operators.sh                # CSV report to stdout, summary to stderr
./find-unmanaged-operators.sh > report.csv   # capture just the CSV
DEBUG=1 ./find-unmanaged-operators.sh        # also print the intermediate workdir
```

### Output columns (stdout CSV)

| Column | Meaning |
|---|---|
| `namespace` | Namespace of the workload |
| `workload` | Deployment/StatefulSet name |
| `kind` | `Deployment` or `StatefulSet` |
| `install_method` | `helm`, `flux-kustomize`, `argocd-or-manual`, or `manual-or-unknown` |
| `helm_release` | Helm release name, when installed by Helm |
| `suspected_crds` | Semicolon-separated CRDs the workload's RBAC suggests it manages |

## Caveats

- The workload match is heuristic: a controller with an unusual name and no
  controller-runtime-style args can be missed, and a non-operator workload
  named `*-manager` can appear. Treat the report as a starting inventory,
  not an authoritative audit.
- RBAC-based CRD attribution requires the operator to use a dedicated
  ServiceAccount; operators running as `default` with broad cluster roles
  will show inflated or empty `suspected_crds`.
