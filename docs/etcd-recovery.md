# Cluster outage runbook: etcd quorum, job pile-ups, node DNS

Written after an outage where every k3s server was down and the API never came back. It covers three problems that fed each other.
Commands run on the node named in each heading (over SSH), not from inside the cluster. `<node>` means whichever node has the problem.

## Quick triage

| Symptom | Go to |
| --- | --- |
| No API, all servers stopped or only one of two is up | [etcd lost quorum](#etcd-lost-quorum) |
| API answers `503` right after start | [Slow start is normal](#slow-start-is-normal) |
| k3s keeps exiting with `status=1/FAILURE`, load in the tens, etcd `took too long` | [Job pile-up](#job-pile-up-overloads-the-control-plane) |
| A node can't pull images, its clock is off | [Node DNS broken](#node-dns-broken) |
| A removed server still shows as `NotReady` control-plane/etcd | [Rejoin a node as an agent](#rejoin-a-node-as-an-agent) |

## etcd lost quorum

**Cause.** With an even number of etcd members, losing any one stops the cluster. A 2-member etcd needs both. Two servers is no more available than one, and it fails more often.

**Check** (on the server that should survive):

```sh
systemctl is-active k3s
sudo journalctl -u k3s --since "2 hours ago" --no-pager | grep -iE "etcd|fatal|panic|leader|quorum|killed"
free -h; uptime; dmesg -T | grep -iE "oom|killed process|under-voltage|i/o error"
```

If k3s shows `inactive (dead)` with `status=0/SUCCESS`, someone stopped it. It did not crash.

**Fix.** Make the surviving server a single-member cluster, using the same flags as the service unit:

```sh
sudo k3s server --cluster-reset <same flags as the unit's ExecStart>
sudo systemctl start k3s
```

Look for `started as single-node` and `elected leader` in the journal. Back up `/var/lib/rancher/k3s/server/db` first if the data is not otherwise recoverable.

**Afterwards, keep an odd number of servers (1 or 3).** Extra nodes should join as agents.

## Slow start is normal

k3s on a small ARM board takes minutes to become ready: etcd defrag, container runtime, kubelet, then every pod. During that time `systemctl status` shows `activating` and the API returns `503 ServiceUnavailable` or `runtime core not ready`.

- `systemctl start k3s` blocks until ready.
- **Do not `systemctl stop k3s` while it is `activating`.** A stop at that point throws the startup away and starts the wait over.

## Job pile-up overloads the control plane

**Cause.** A CronJob with the default `concurrencyPolicy: Allow` starts a new run on schedule even when the last one is stuck (node down, image can't be pulled, job hangs).
Stuck Jobs accumulate into the hundreds per CronJob. On restart the scheduler re-evaluates thousands of unschedulable pods, etcd requests slow to seconds, and k3s exits. It then restarts into the same pile.

**Check:**

```sh
kubectl get cronjob -A
kubectl get jobs,pods -A --no-headers | awk '{print $1}' | sort | uniq -c | sort -rn | head
kubectl get pods -A --no-headers -o custom-columns=NS:.metadata.namespace,PH:.status.phase,DEL:.metadata.deletionTimestamp,NODE:.spec.nodeName | sort | uniq -c | sort -rn | head
```

Signs: thousands of `Pending` pods with no node, many with a deletion timestamp, owned by Jobs.

**Fix.**

1. Suspend the CronJobs. This stops new runs only. Existing Jobs and pods stay.

   ```sh
   kubectl -n <ns> get cronjob -o name | xargs -I{} kubectl -n <ns> patch {} -p '{"spec":{"suspend":true}}'
   ```

2. Delete the Jobs, then **their pods**. Deleting a Job leaves its pods orphaned until the garbage collector reaches them, which is slow under load.

   ```sh
   kubectl -n <ns> get jobs --no-headers -o custom-columns=N:.metadata.name,O:.metadata.ownerReferences[0].kind \
     | awk '$2=="CronJob"{print $1}' | xargs -n 200 kubectl -n <ns> delete job --wait=false
   kubectl -n <ns> delete pods -l job-name --force --grace-period=0 --wait=false
   ```

   Use one label-based call, not one delete per pod. Do it while the API is up, in short windows. App pods don't carry the `job-name` label.

3. **Check the exit status, not a line count.** When the API is down, `kubectl get pods | wc -l` prints `1` (the error line), which looks like "nothing left". Use `if out=$(kubectl ...); then ...; fi`.

4. **If k3s dies before the deletes land,** start it with the scheduler and controller-manager off, delete the pile, let load drop, then remove the override and restart normally:

   ```ini
   # /etc/systemd/system/k3s.service.d/override.conf (temporary)
   [Service]
   ExecStart=
   ExecStart=/usr/local/bin/k3s server <same flags> --disable-scheduler --disable-controller-manager
   ```

   Then `sudo systemctl daemon-reload && sudo systemctl restart k3s`.

**Prevent it.** Set these before unsuspending the CronJobs (in the manifests or chart, not as a live patch):

| Setting | Why |
| --- | --- |
| `concurrencyPolicy: Forbid` | The main fix. Skips a run while the last one is active |
| `startingDeadlineSeconds: 120` | No catch-up for runs missed while the cluster was down |
| `jobTemplate.spec.activeDeadlineSeconds` | Kills a run that hangs |
| `jobTemplate.spec.backoffLimit: 0` or `1` | Stops retries from multiplying pods |
| `jobTemplate.spec.ttlSecondsAfterFinished` | Removes finished Jobs and pods |
| `successfulJobsHistoryLimit: 1`, `failedJobsHistoryLimit: 1` | Caps history |
| container `resources.requests` / `limits` | Stops a burst from starving the node |

Also keep every node able to pull images. Stuck pulls are what make runs hang in the first place.

## Node DNS broken

**Symptom.** On one node `docker pull` fails with `lookup <registry> on 127.0.0.53:53: i/o timeout`, every registry fails, and `timedatectl` says `System clock synchronized: no` (NTP resolves its server through the same resolver).

**Find which layer is broken** (on `<node>`):

```sh
dig +short @127.0.0.53 registry-1.docker.io   # the local stub
dig +short @<router-or-1.1.1.1> registry-1.docker.io   # upstream
```

| Stub | Upstream | Meaning |
| --- | --- | --- |
| refused / timeout | works | `systemd-resolved` is wedged. Fix below |
| works | fails | The upstream DNS server is broken. Point at another one |
| both fail | | No network path. Check the link, gateway, firewall |

**Fix a wedged stub** (needs sudo):

```sh
sudo systemctl restart systemd-resolved
getent ahostsv4 registry-1.docker.io | head -2
sudo systemctl restart systemd-timesyncd; sleep 10; timedatectl | grep synchronized
docker pull <an image the node needs>
```

If the restart does not help, bypass the stub: `sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf`.
To pin servers permanently, add `/etc/systemd/resolved.conf.d/dns.conf` with `[Resolve]` and `DNS=1.1.1.1 8.8.8.8`, then restart `systemd-resolved`. `resolvectl dns <iface> ...` is temporary and lost on reboot.

**Gotcha.** `resolvectl query` can return only IPv6 addresses for a registry. If the node has no IPv6 default route those are unreachable. Test with `getent ahostsv4`.

## Rejoin a node as an agent

Use this for a node that used to be a server and now holds stale etcd state after a cluster reset. As an agent it only runs pods, and etcd stays at an odd member count.

There are two small files to create on the node, and one command on a server. Nothing in the original unit is edited.

**1. On a surviving server:** delete the stale node object so the node registers fresh.

```sh
kubectl delete node <node>
kubectl -n kube-system get secret <node>.node-password.k3s   # should be NotFound
```

**2. On `<node>`:** stop k3s and delete the stale etcd data.

```sh
sudo systemctl stop k3s
sudo rm -rf /var/lib/rancher/k3s/server/db
```

**3. On `<node>`:** write the join settings to `/etc/rancher/k3s/config.yaml`. k3s reads this file for its flags, so the token does not have to sit in the unit file.

```sh
sudo mkdir -p /etc/rancher/k3s
sudo install -m 600 /dev/null /etc/rancher/k3s/config.yaml
printf 'server: https://<server-ip>:6443\ntoken: <token>\ndocker: true\nnode-ip: <this-node-ip>\n' | sudo tee /etc/rancher/k3s/config.yaml >/dev/null
```

`<token>` is the `--token` value from the node's old unit, or `/var/lib/rancher/k3s/server/node-token` on a server. Mode 600 keeps it root-only.
Drop `docker: true` if the node uses the built-in containerd.

**4. On `<node>`:** switch the service from server to agent with a systemd drop-in.

```sh
sudo mkdir -p /etc/systemd/system/k3s.service.d
printf '[Service]\nExecStart=\nExecStart=/usr/local/bin/k3s agent\n' | sudo tee /etc/systemd/system/k3s.service.d/agent.conf >/dev/null
sudo systemctl daemon-reload
sudo systemctl start k3s     # blocks until ready; activating for a few minutes is normal
```

**What `agent.conf` does.** A file in `/etc/systemd/system/<unit>.d/*.conf` is a *drop-in*. systemd merges it over the main unit, so you can change one setting without editing the original `k3s.service`.
This one says:

```ini
[Service]
ExecStart=                          # empty line clears the old ExecStart (the long "k3s server --server ... --token ..." command)
ExecStart=/usr/local/bin/k3s agent  # new command: run as an agent, nothing else
```

The empty `ExecStart=` is required. A service takes only one `ExecStart`, so without clearing it systemd refuses to start. With it, the old server command and its flags (`--etcd-arg`, `--disable=...`, `--tls-san`) no longer run.
The remaining settings (`--server`, `--token`, `--docker`, `--node-ip`) come from `config.yaml` instead.

To go back to a server, delete `agent.conf` and run `sudo systemctl daemon-reload && sudo systemctl restart k3s`. The original unit is still in place, and the backup is optional.
See what systemd actually runs with `systemctl cat k3s`. The drop-in is listed under the main unit.

**Check** from a server: `kubectl get nodes` shows `<node>` as `Ready` with no role (no `control-plane`, no `etcd`).

`kubectl` on the agent itself is expected to fail with `permission denied` on `config.yaml` or `k3s.yaml`. The config is root-only, and an agent has no API server.
Run `kubectl` on a server instead.

If the kubelet loops on `NodePasswordValidationFailed: hash does not match`, delete its node-password secret:
`kubectl -n kube-system delete secret <node>.node-password.k3s`.

## Rules learned

- Do not stop k3s while it is `activating`. Wait for `active`.
- Check a failed command's exit status. A line count of `1` can be an error message.
- Keep etcd at 1 or 3 members.
- Suspend CronJobs, delete the Jobs, then delete the pods. All three, in that order.
- A k3s unit with `--token` in `ExecStart` exposes the join token to every user via `systemctl cat`. Put it in a root-only environment file and rotate it if it was exposed.
- A service set to `enabled` restarts after a reboot. If a pile is still there, it comes back.
