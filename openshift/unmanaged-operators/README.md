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

The intended audience is a platform team inventorying what **app teams**
have installed outside the sanctioned operator onboarding process.
Everything the platform itself manages is therefore excluded by default:
OLM/OperatorHub installs and their operands, OpenShift's own CVO-managed
operators, and ACM/Open Cluster Management agents pushed from a hub.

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
- **OLM group association**: an OLM-installed operator often creates extra
  CRDs in its own API group at runtime (e.g. the NetApp Trident operator's
  CSV owns only `tridentorchestrators.trident.netapp.io`, then installs
  `tridentbackends.trident.netapp.io` etc. itself). Any CRD whose group —
  or parent domain — matches a CSV-owned CRD's group is therefore treated
  as OLM-associated and excluded (counted in the summary).
- **Workload heuristic**: Deployments/StatefulSets not owned by a CSV (no
  `ClusterServiceVersion` ownerReference, no `olm.owner` label) whose name
  contains `operator`/`controller`/`manager`, or whose container args look
  like controller-runtime (`--leader-elect`, `--metrics-bind`,
  `--health-probe`).
- **Platform exclusion**: OpenShift's own operators (ingress, monitoring,
  marketplace, …) are managed by the Cluster Version Operator, not OLM, so
  they'd otherwise pass the "no CSV ownership" test. Workloads in
  `openshift-*`/`kube-*` namespaces, or carrying an
  `include.release.openshift.io/*` annotation (the CVO's ownership marker),
  are skipped and counted in the summary. Set `INCLUDE_PLATFORM=1` to
  include them.
- **ACM hub exclusion**: on clusters managed by Red Hat Advanced Cluster
  Management (upstream: Open Cluster Management), the hub pushes a
  klusterlet agent and per-addon controllers (policy, application, search,
  observability) to the cluster via `ManifestWork` — not via OLM. Workloads
  in `open-cluster-management*`/`multicluster-engine` namespaces, or
  owner-referenced by an `AppliedManifestWork` (the work agent's ownership
  marker, which also catches hub-pushed workloads in app namespaces), are
  skipped and counted in the summary. Set `INCLUDE_HUB=1` to include them.
  OCM's own CRDs (`*.open-cluster-management.io`) are likewise filtered
  from the CRD inventory.
- **Install-method guess**: Helm labels/annotations
  (`app.kubernetes.io/managed-by: Helm`, `meta.helm.sh/release-name`), Flux
  kustomize labels, and Argo CD instance labels.
- **CRD attribution**: the workload's ServiceAccount RBAC is walked
  (RoleBindings/ClusterRoleBindings → Roles/ClusterRoles) to find which
  non-OLM CRD API groups it has permissions on.
- **Operand exclusion**: workloads that are really *children* of an
  OLM-managed operator are skipped and listed separately in the summary.
  A workload is treated as an operand when it is owner-referenced by a
  custom resource in an OLM-associated group, or when every custom
  (dotted, non-platform) API group in its RBAC is OLM-associated — e.g.
  the `trident-controller` Deployment created by the Trident operator.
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
INCLUDE_PLATFORM=1 ./find-unmanaged-operators.sh  # include openshift-*/kube-* platform workloads
INCLUDE_HUB=1 ./find-unmanaged-operators.sh       # include ACM/OCM hub-managed agents and addons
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

- Anything you install yourself into an `openshift-*` or `kube-*` namespace
  is treated as platform and skipped by default — rerun with
  `INCLUDE_PLATFORM=1` if you deploy your own workloads there.

- The workload match is heuristic: a controller with an unusual name and no
  controller-runtime-style args can be missed, and a non-operator workload
  named `*-manager` can appear. Treat the report as a starting inventory,
  not an authoritative audit.
- RBAC-based CRD attribution requires the operator to use a dedicated
  ServiceAccount; operators running as `default` with broad cluster roles
  will show inflated or empty `suspected_crds`.
- Operand exclusion errs toward reporting: a workload with wildcard RBAC
  (`*` apiGroups) or only core-group permissions is never excluded, so an
  OLM operator's operand with unusually broad RBAC can still show up.
  Conversely, a truly manual deployment that only touches another OLM
  operator's CRDs (no API group of its own) would be skipped — check the
  "skipped: operands" list in the summary if something seems missing.
