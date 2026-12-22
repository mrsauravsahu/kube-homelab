# llama-cpp

Qwen3.5-9B served by `llama-server` (llama.cpp, CUDA) on MSI-PC-LINUX's GTX 1070 Ti, exposed to the cluster as a selector-less Service.

- URL: `http://llama-cpp.inference.svc.cluster.local:8080/v1` (OpenAI-compatible: `/v1/chat/completions`, `/v1/models`)
- Model: `qwen3.5-9b`, 64K context, about 30 tok/s generation
- Host side: `systemctl --user status llama-qwen3.5-9b` on MSI-PC-LINUX (linger enabled, starts at boot)

## install/upgrade
kubectl apply -f llama-cpp.yaml

## test
kubectl -n inference run llm-check --rm -i --restart=Never --image=curlimages/curl -- \
  curl -s http://llama-cpp.inference.svc.cluster.local:8080/v1/models

## uninstall
kubectl delete -f llama-cpp.yaml
