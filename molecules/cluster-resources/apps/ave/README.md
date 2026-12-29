# ave

[ave](https://github.com/mrsauravsahu/friday/tree/main/automated-video-editing), the automated
video editing server, at the `ingress.host` set in
`config/externals/ave/values.yaml`, in namespace `homelab--ave`. Deployed with
`helm` directly (no terraform). `ave.mrsauravsahu.in` is something else: the web app on GitHub Pages.

**ave has no login.** Anyone who can open it can run commands in its container and read or delete
its media. Keep it on the LAN or a private tunnel (Tailscale), never the public internet.

| Release | Chart | Values |
| --- | --- | --- |
| `homelab-app-data-ave` | `lib/helm-chart-openebs-persistence` | `config/externals/ave/pv.values.yaml` |
| `ave` | `apps/ave` (ave, a MongoDB for its chats, the ingress) | `config/externals/ave/values.yaml` |

Run all commands from `molecules/cluster-resources`, except step 1.

## 1. Build the image

On an arm64 machine, from `automated-video-editing/` in the `friday` repo:

```bash
docker build --platform linux/arm64 -t ghcr.io/mrsauravsahu/ave:0.1.0 .
```

Then copy it straight to `pi`, with no registry (k3s runs on Docker there):

```bash
docker save ghcr.io/mrsauravsahu/ave:0.1.0 | gzip | ssh <user>@<pi> 'gunzip | docker load'
```

Or push it to a private registry and set `imagePullSecrets`. Keep that registry private: the image
contains FFmpeg and MLT, and publishing it brings GPL/LGPL obligations.

## 2. Create the host dirs (on node `pi`)

```bash
sudo mkdir -p /homelab/drives/drive-2tb-1/app-data/ave/{data,mongo}
sudo chown 1000:1000 /homelab/drives/drive-2tb-1/app-data/ave/data
sudo chown 999:999 /homelab/drives/drive-2tb-1/app-data/ave/mongo
```

## 3. Namespace, secrets, cert issuer

```bash
kubectl create namespace homelab--ave

# hex, because the password goes into a URL
kubectl -n homelab--ave create secret generic ave \
  --from-literal=mongo-password="$(openssl rand -hex 24)"

kubectl get secret cloudflare-apikey-secret -n homelab -o yaml | \
  sed 's/namespace: homelab$/namespace: homelab--ave/' | \
  grep -vE '^\s+(resourceVersion|uid|creationTimestamp):' | kubectl apply -f -

kubectl apply -n homelab--ave -f cert-issuers/issuer-prod--homelab-ave.yaml
```

## 4. Install

```bash
NS=homelab--ave

helm upgrade --install homelab-app-data-ave ./lib/helm-chart-openebs-persistence \
  -n $NS -f config/externals/ave/pv.values.yaml

helm upgrade --install ave ./apps/ave \
  -n $NS -f config/externals/ave/values.yaml
```

DNS: add a DNS-only (not proxied) record for `ingress.host`, pointing at the ingress's private address,
like the other subdomains.

Check:

```bash
kubectl -n $NS get pods,pvc,certificate
kubectl -n $NS logs deploy/ave -f
kubectl -n $NS port-forward svc/ave 3000   # then open http://localhost:3000
```

## 5. Models, LUTs and fonts

They live on the drive, not in the image. Ingest needs these two Whisper models:

```bash
kubectl -n $NS exec deploy/ave -- distributed/bin/fetch-model base.en
kubectl -n $NS exec deploy/ave -- distributed/bin/fetch-model silero-v5.1.2
```

ave ships no LUTs: clone LUT packs from GitHub into `app-data/ave/data/luts` on `pi` (ave README,
"LUTs"), and copy fonts into `app-data/ave/data/fonts`. Without
them, an edit that uses one renders ungraded or in another font.

## On another cluster

The chart itself has no homelab settings. Write your own values file with at least:

```yaml
image:
  repository: <where you pushed the image>
nodeSelector:
  kubernetes.io/arch: arm64   # or whatever the image was built for
ingress:                      # optional; without it use kubectl port-forward
  enabled: true
  host: ave.example.com
  className: nginx
  tlsSecret: ave-tls
  annotations:
    cert-manager.io/cluster-issuer: <your issuer>
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
ave:
  pvc: <an existing PVC>
```

It also needs the `ave` secret from step 3, and a PVC with a `data` dir owned by uid 1000 and a `mongo`
dir owned by uid 999.

## Upgrade

Build and load a new tag, bump `image.tag` in `apps/ave/values.yaml`, then:

```bash
helm upgrade ave ./apps/ave -n homelab--ave -f config/externals/ave/values.yaml
```

A restart stops any running render or ingest.

## AI features

Work in progress, and off by default. To turn them on, add the flag and a model server to
`ave.extraEnv` in `config/externals/ave/values.yaml`:

```yaml
    - name: AVE_AI_FEATURES
      value: "1"
    - name: OLLAMA_BASE_URL
      value: http://ollama.ollama.svc.cluster.local:11434
    - name: AVE_GENAI_MODEL
      value: <a model that server has>
```

## Notes

- Footage to ingest goes into `app-data/ave/data/library/input` on `pi`, owned by uid 1000.
- Memory: a 4K render takes about 3 GB, and `pi` is short of memory (`docs/tasks.md`). Check
  `free -h` there before rendering.
- MongoDB stays at 4.4.18: later versions do not run on a Raspberry Pi 4.
- Not in the image: Center Audio's script. Pressing Center Audio restarts the server (ave backlog
  6.2).
