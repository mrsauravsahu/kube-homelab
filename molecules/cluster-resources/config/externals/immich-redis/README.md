# immich-redis

Redis for Immich (release `immich-redis`, namespace `homelab-immich`, service
`immich-redis-master`). Immich only stores job queues and cache here, so it runs without
persistence on `pi5`.

Why: on `pi` the AOF fsyncs on the busy data drive made the readiness probe time out
(`Asynchronous AOF fsync is taking too long`), the pod went `0/1`, the service lost its endpoint,
and every Immich job failed with `ECONNREFUSED 10.43.218.53:6379`.

## Apply (run from `molecules/cluster-resources`)

`volumeClaimTemplates` can't change on a StatefulSet, so delete it first. The old pod and its
`redis-data-immich-redis-master-0` PVC stay until you remove them.

```bash
# Pre-pull the image on pi5 (it is only cached on pi). The release uses bitnami/redis:latest;
# if that tag no longer pulls, add `image.repository: bitnamilegacy/redis` to the values file.
sudo docker pull registry-1.docker.io/bitnami/redis:latest    # run on pi5

kubectl -n homelab-immich delete sts immich-redis-master
helm upgrade immich-redis oci://registry-1.docker.io/bitnamicharts/redis --version 25.3.8 \
  -n homelab-immich --reuse-values -f config/externals/immich-redis/values.yaml

kubectl -n homelab-immich get pod immich-redis-master-0 -o wide     # NODE pi5, 1/1
kubectl -n homelab-immich delete pvc redis-data-immich-redis-master-0   # once it is healthy
```

Immich workers reconnect on their own. Jobs that were queued are lost; rerun the library scan and
the thumbnail / metadata jobs.
