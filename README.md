# utilities

General-purpose scripts and functions, organized into subfolders by use case.

## Layout

| Folder | Purpose |
|---|---|
| `openshift/` | Scripts for working with OpenShift clusters (`oc`) |
| `openshift/unmanaged-operators/` | Find operators not installed via OperatorHub / not managed by OLM |

## Scripts

### openshift/unmanaged-operators/find-unmanaged-operators.sh

Discovers operators on an OpenShift cluster that were **not** installed via
OperatorHub and are **not** managed by OLM: operator-like workloads with no
OLM ownership (with a guess at how each was installed — Helm, Flux, Argo CD,
or manual — and the CRDs it appears to manage), plus CSVs that have no
Subscription (OLM-managed but applied directly rather than through
OperatorHub). See `openshift/unmanaged-operators/README.md` for details.

Requires `oc` (logged in with cluster-read) and `jq`; `helm` is optional
for release cross-referencing.

```bash
./openshift/unmanaged-operators/find-unmanaged-operators.sh                # CSV report to stdout
./openshift/unmanaged-operators/find-unmanaged-operators.sh > report.csv
DEBUG=1 ./openshift/unmanaged-operators/find-unmanaged-operators.sh        # also prints intermediate workdir
```
