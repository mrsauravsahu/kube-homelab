# immich

Live release `immich` (chart `immich-0.10.3`, namespace `homelab-immich`). `values.yaml` here is
stale; the live values are the truth: `helm -n homelab-immich get values immich -o yaml`
(it holds the DB password, so never paste it into the repo).

## Workers (`server.controllers.main.containers` in `values.yaml`)

The `immich-server` pod runs `main` (API, `IMMICH_WORKERS_INCLUDE=api`) plus background worker
containers (`IMMICH_WORKERS_EXCLUDE=api`). Each worker takes ~500 MB on `pi`, which is short on
memory. `values.yaml` sets `worker2: null`, leaving `worker` and `worker1`.

`null` does not delete a key with `--reuse-values`, so use `--reset-then-reuse-values`:

```bash
# from molecules/cluster-resources
helm upgrade immich oci://ghcr.io/immich-app/immich-charts/immich --version 0.10.3 \
  -n homelab-immich --reset-then-reuse-values -f config/externals/immich/values.yaml
```

Careful: `values.yaml` is stale, and `-f` overrides the live values with it (e.g. `image.tag` is
`v1.119.0`, live is `v2.6.1`). Bring those keys in line with the live values first, or the upgrade
will roll the image back. To touch only the workers, skip the file:
`--reset-then-reuse-values --set server.controllers.main.containers.worker2=null`.

The server pod is recreated (a few minutes of downtime). To go down to 1 worker, also set
`worker1: null`. Workers can't move to `pi5`: the pod mounts local PVs pinned to `pi`.

## Memory limits (`resources` on `main`, `worker`, `worker1`)

Each container has a memory request and limit, so a worker that grows is OOM-killed and restarts
by itself, and the API container keeps its reserved memory. Values: request 512Mi / limit 1Gi
on `main` and each worker (live use on 2026-12-21: `main` ~430Mi, workers ~800Mi each). Re-check and adjust:

```bash
kubectl -n homelab-immich top pod --containers
kubectl -n homelab-immich get pod -l app.kubernetes.io/name=server -o jsonpath='{range .items[*].status.containerStatuses[*]}{.name}{" restarts="}{.restartCount}{" last="}{.lastState.terminated.reason}{"\n"}{end}'
```

Apply the same way as the workers (`--reset-then-reuse-values`). Mind the stale-values warning
above: `-f values.yaml` also resets `image.tag`.
