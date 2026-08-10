# utilities

General-purpose scripts and functions, organized into subfolders by use case.

## Layout

| Folder | Purpose |
|---|---|
| `openshift/` | Scripts for working with OpenShift clusters (`oc`) |

## Scripts

### openshift/operators.sh

Discovers operator-like workloads on an OpenShift cluster that are **not**
managed by OLM, and reports how each one was likely installed (Helm, Flux,
Argo CD, or manual) along with the CRDs it appears to manage.

Requires `oc` (logged in with cluster-read) and `jq`; `helm` is optional
for release cross-referencing.

```bash
./openshift/operators.sh                # CSV report to stdout
./openshift/operators.sh > report.csv
DEBUG=1 ./openshift/operators.sh        # also prints intermediate workdir
```
