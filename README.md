# utilities

General-purpose scripts and functions, organized into subfolders by use case.

## Layout

| Folder | Purpose |
|---|---|
| `openshift/` | Scripts for working with OpenShift clusters (`oc`) |
| `openshift/multi-oc/` | Run a single `oc` command against multiple clusters |
| `openshift/unmanaged-operators/` | Find operators not installed via OperatorHub / not managed by OLM |

## Scripts

### openshift/multi-oc/

Runs a single `oc` command against multiple OpenShift clusters defined in an
input file, with optional parallelism, per-cluster output files, and
token or username/password auth. Credentials are prompted interactively
(hidden, fed to `oc login` over stdin) so they never land in shell history,
`ps` output, or on disk. See `openshift/multi-oc/README.md` for details.

```bash
cd openshift/multi-oc
cp clusters.conf.example clusters.conf   # then edit with your clusters
./bin/multi-oc -f clusters.conf -- get nodes
./bin/multi-oc -f clusters.conf -c prod,dr -p 4 -- get clusteroperators
```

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
