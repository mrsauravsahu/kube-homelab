# chat-ui

Hugging Face Chat UI (`ghcr.io/huggingface/chat-ui-db`, app + embedded MongoDB) for chatting with the homelab LLM from a phone.

- URL: http://chat.100.114.222.43.nip.io (tailnet only: nip.io resolves to the pi's Tailscale IP; install Tailscale on the phone)
- Backend: `http://llama-cpp.inference.svc.cluster.local:8080/v1` (see `config/externals/llama-cpp`), model `qwen3.5-9b`
- Data: PVC `chat-ui-data` (5Gi, local-path), MongoDB files in `/data/db`
- No login: anyone on the tailnet can use it. For HTTPS + login, add a Cloudflare record for `chat.mrsauravsahu.in`, a namespace Issuer like the other apps, and Keycloak via `OPENID_CONFIG`.

## install/upgrade
kubectl apply -f chat-ui.yaml

## logs
kubectl -n homelab-chat-ui logs deploy/chat-ui -f

## uninstall
kubectl delete -f chat-ui.yaml   # also deletes the PVC and chat history
