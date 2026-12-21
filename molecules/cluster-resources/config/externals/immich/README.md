# immich

Live release `immich` (chart `immich-0.10.3`, namespace `homelab-immich`). `values.yaml` here is
stale; the live values are the truth: `helm -n homelab-immich get values immich -o yaml`
(it holds the DB password, so never paste it into the repo).

## Workers (`workers.values.yaml`)

The `immich-server` pod runs `main` (API, `IMMICH_WORKERS_INCLUDE=api`) plus background worker
containers (`IMMICH_WORKERS_EXCLUDE=api`). Each worker takes ~500 MB on `pi`, which is short on
memory. `workers.values.yaml` deletes `worker2`, leaving `worker` and `worker1`.

`null` does not delete a key with `--reuse-values`, so use `--reset-then-reuse-values`:

```bash
# from molecules/cluster-resources
helm upgrade immich oci://ghcr.io/immich-app/immich-charts/immich --version 0.10.3 \
  -n homelab-immich --reset-then-reuse-values -f config/externals/immich/workers.values.yaml
```

The server pod is recreated (a few minutes of downtime). To go down to 1 worker, also set
`worker1: null` in the file. Workers can't move to `pi5`: the pod mounts local PVs pinned to `pi`.
