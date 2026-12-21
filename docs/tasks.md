# Tasks

Open follow-ups for kube-homelab.

## Outage follow-ups (2026-12-06) — do first

Both servers were down and `pi` then crash-looped. What happened and the fixes are in [etcd-recovery.md](etcd-recovery.md).

Done:

- [x] `pi` reset to a single-member etcd (`--cluster-reset`)
- [x] `pi5` DNS and clock fixed (`systemd-resolved` restart), image pulls work
- [x] `pi5` rejoined as a k3s **agent** (`agent.conf` drop-in + `/etc/rancher/k3s/config.yaml`), node Ready
- [x] `payobills` `transaction-syncer-*` CronJobs suspended; their Jobs and ~2,400 orphaned pods deleted
- [x] 14 pods stuck Terminating on `msi-pc-linux` force-deleted
- [x] 10 Rancher namespaces + `homelab-grafana` stuck Terminating removed (stale `v1.ext.cattle.io` APIService deleted, dead `controller.cattle.io/namespace-auth` finalizers stripped)
- [x] Rancher `cleanup-job` in `kube-system` deleted (failed 2026-03-28)

Also done (later):

- [x] `payobills` CronJobs hardened live and still **suspended**. They are hand-made and not in any repo; follow-ups are in `payobills/docs/tasks.md`
- [x] `cleanup-admin` ClusterRoleBinding and `cleanup-service-account` deleted (it was `cluster-admin`)
- [x] `affine-postgres` recovered: the 8-byte all-zero `pg_logical/replorigin_checkpoint` moved aside (`replorigin_checkpoint.bad-2026-12-06`), `affine` scaled back up. Full copy of the data dir at `/homelab/drives/drive-2tb-1/app-data/affine/postgres.bak-2026-12-06` on `pi`
- [x] `.DS_Store` in `.gitignore`
- [x] `msi-pc-linux` node object deleted (it was NotReady since 2026-10-31). The cluster is `pi` (server) + `pi5` (agent)

Open:

- [ ] **Rejoin `msi-pc-linux` as a k3s agent** (192.168.200.199, Ubuntu 26.04, docker 29.1.3). Same recipe as `pi5`, see "Rejoin a node as an agent" in [etcd-recovery.md](etcd-recovery.md): power it on, fix DNS/clock first (`getent ahostsv4 registry-1.docker.io`, `timedatectl`), `sudo systemctl stop k3s` and `rm -rf /var/lib/rancher/k3s/server/db` if it was a server, write `/etc/rancher/k3s/config.yaml` (`server: https://192.168.200.200:6443`, `token`, `docker: true`, `node-ip: 192.168.200.199`), add the `agent.conf` drop-in. The node object is already deleted, so it registers fresh
- [ ] **PVs pinned to `msi-pc-linux`** keep these workloads Pending until the node is back: `pv-homelab-app-data-ollama` (`ollama`), `pv-homelab-app-data-postgresql--openwebui` (`homelab-openwebui`) and the `local-path` volume `redis-data-infra-redis-master-0` (`payobills-infra`). Their data is on that node's disk, so rejoin it with the same hostname and paths. Do not delete those PVs/PVCs
- [ ] `payobills` CronJobs: export to a manifest or ArgoCD app, set resources, then unsuspend. See `payobills/docs/tasks.md`. Also there: `infra-redis-master-0` Pending (PV pinned to `msi-pc-linux`)
- [ ] Delete the Affine leftovers once Affine is confirmed healthy: `postgres.bak-2026-12-06`, `pg_logical/replorigin_checkpoint.bad-2026-12-06`, and the 152 MB `core` dump in the postgres data dir
- [ ] `victoria-metrics-...-server-0` and `loki-stack-0` are stuck `ContainerCreating` on `pi5`: their `local-path` volume dirs (`/var/lib/rancher/k3s/storage/pvc-..._homelab-victoria-metrics_...` and `..._homelab_storage-loki-stack-0`) do not exist there. Find where the data is (`pi` or `msi-pc-linux`), then either recreate the dir on the node the PV is pinned to, or delete the PVC to start empty (loses metrics/logs history)
- [ ] `loki-stack-chunks-cache-0` is Pending: `Insufficient memory` on `pi` and `pi5`. Lower its memory request or move something off `pi`
- [ ] `svclb-ingress-nginx-controller` shows Error with 60 restarts. Its containers are Running on `pi` now, so check whether it is still a problem
- [ ] 71 `*.cattle.io` CRDs are still installed from Rancher. **Do not delete `addons.k3s.cattle.io` or `etcdsnapshotfiles.k3s.cattle.io`: those are k3s's own.** The Rancher ones (`management`, `catalog`, `provisioning`, `fleet`, `project`...) hold ~400 stale objects; deleting a CRD deletes them
- [ ] The `pi5` k3s unit still holds the join token in plain text (`systemctl cat k3s` shows it). Move it to a root-only env file and rotate it
- [ ] `k3s` on `pi` is `enabled`, so a reboot starts it again. If a Job pile is ever back, clear it before rebooting

## Cluster stability (2026-11-07)

The API keeps dropping and `pi` carries almost everything.

- [x] ~~**`pi5` can't pull any image.**~~ Fixed 2026-12-06: `systemd-resolved` stub was wedged, see [etcd-recovery.md](etcd-recovery.md). Original notes: 107 of 110 pods there are `ImagePullBackOff` (argo-cd controller, loki, victoria-metrics, payobills parser, `svclb-ingress-nginx`), from every registry. Diagnose on `pi5`:
  ```sh
  docker pull rancher/klipper-lb:v0.4.9
  df -h / /var/lib/docker
  timedatectl | grep -E "Local time|synchronized"
  cat /etc/docker/daemon.json
  resolvectl query registry-1.docker.io
  sudo journalctl -u docker --since "1 hour ago" --no-pager | grep -iE "error|pull" | tail -10
  ```
- [ ] **`pi5` kubelet restarts** every 5–50 min with `NodePasswordValidationFailed: hash does not match`. Re-check now that `pi5` is a fresh agent; it was Ready after rejoining
- [x] ~~**etcd has only 2 members**~~ Now a single member on `pi`; `pi5` is an agent. If you want HA later, go to 3 servers (e.g. add `msi-pc-linux`), not 2
- [ ] **`pi` is out of memory:** 70 MB free, 100 MB swap full, `kswapd0` at 32%, ~50% system CPU, load ~11 on 4 cores. `k3s-server` restarts under it. Stopgap zram:
  ```sh
  sudo apt install zram-tools
  echo -e "ALGO=zstd\nPERCENT=50" | sudo tee /etc/default/zramswap
  sudo systemctl restart zramswap
  ```
- [x] ~~`msi-pc-linux` NotReady since 2026-10-31~~ Node removed 2026-12-06, rejoin as an agent is tracked in the outage section above
- [ ] User `systemd` for `pi` has 29h CPU this boot: `systemctl --user list-units --state=running`
- [ ] Later: move k3s from Docker to its built-in containerd (`dockerd` + `containerd` ≈ 38% CPU on `pi`)

## Immich performance (blocked on `pi5` image pulls)

Biggest memory on `pi`: prometheus-server 1.1 GB, immich-server 1.08 GB (api + 3 workers), keycloak 527 MB, immich-machine-learning 227 MB.

- [ ] Move `immich-machine-learning` to `pi5` (doesn't need `/data`); give it a model cache volume on `pi5`
- [ ] Move `prometheus-server` to `pi5`. Its `local-path` PVC is pinned to `pi`, so metrics history resets
- [ ] Move `immich-redis` to `pi5` without persistence (AOF fsync stalls on `pi` kept it unready and stopped all Immich jobs): `config/externals/immich-redis/README.md`
- [ ] Cut Immich workers from 3 to 2 (~500 MB), then to 1 if `pi` is still short: `config/externals/immich/README.md`. Original note: cut from 3 to 1 (~500–700 MB). Repo values are stale (live: chart `immich-0.10.3`, `v2.6.1`; repo: `v1.119.0`, no worker containers). Get live values first:
  ```sh
  helm -n homelab-immich get values immich -o yaml
  ```
- [ ] Consider moving `drive-2tb-1` to `pi5` (better USB power budget), then re-pin its PVs to `pi5`

## Immich recovery follow-ups (2026-11-06)

- [x] Postgres recovered: empty `pg_logical/replorigin_checkpoint` moved aside, clean `pg_dumpall` taken
- [ ] Recreate the externals PV with the `Pictures` path (helm steps: scale server to 0, delete PVC + PV, `helm upgrade --install homelab-app-data-immich-externals ./lib/helm-chart-openebs-persistence`)
- [ ] External library `Pi`: add `/externals`, remove `/externals/2017|2018|2026`, then scan
- [ ] Affine Postgres has the same `replication checkpoint has wrong magic 0` crash; apply the same fix
- [ ] Back up `Pictures` off `drive-2tb-1` (only copy, on the drive that lost power)
- [ ] Rotate the DB passwords exposed on public branch `chore/local-stuff`, then delete that branch

## Certificates / Cloudflare (2026-11-07)

- [x] Reissued with the working token: immich, grafana, hajimari, minio, nocodb, owncloud (now on the TLS ingress chart)
- [ ] Copy the token into `homelab-affine`, `homelab-n8n`, `homelab-openwebui`, `argo-cd`
- [ ] Update the token at its source so a redeploy doesn't restore the old one
- [ ] Owncloud HTTPS fails over VPN but works via `192.168.200.200`. Check which node owns `100.114.222.43` (`tailscale status`); `pi5`'s `svclb` is broken

## OwnCloud upload limits (2026-11-05)

Uploads failed on ingress-nginx's default 1 MB body limit. Fixed by adding body-size annotations to `owncloud-ingress`. Most uploads now work.

- [x] Add ingress annotations: `proxy-body-size: "0"`, `proxy-request-buffering: "off"`, read/send timeouts `600`
  - `molecules/cluster-resources/config/externals/owncloud/ingress.values.tftpl`
- [x] Apply: `helm upgrade owncloud-ingress ./lib/helm-chart-homelab-ingress -n homelab --reuse-values -f /tmp/oc-ing.yaml`
- [x] Add `OWNCLOUD_MAX_UPLOAD` env (`.Values.owncloud.maxUpload`, default `20G`)
  - `molecules/cluster-resources/apps/owncloud/templates/deployment.yaml`
- [ ] Test an upload over 100 MB. If it fails with an owncloud size error:
  ```sh
  helm upgrade owncloud ./apps/owncloud -n homelab --reuse-values
  k -n homelab rollout status deploy/owncloud
  ```
- [ ] Commit on branch `fix-owncloud-upload-limit` (based on latest `main`), push, open a PR
- [ ] If uploads fail again, check the controller logs:
  ```sh
  k -n ingress-nginx logs deploy/ingress-nginx-controller --tail=200 | grep -iE "too large|413"
  ```

## Notes

- Deploys use `helm` directly. Terraform is no longer run, so `.tftpl` files are reference only.
- Always pass `--reuse-values`. The repo's values files lag the cluster (domain, image tag, TLS).
- Nextcloud has the same 1 MB ingress default and a stray `k` typo in `trusted_domains` (`config/externals/nextcloud/values.yaml`). Fix those if you use it.
