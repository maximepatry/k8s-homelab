# Hermes Agent (Telegram)

[Hermes Agent](https://hermesagent.com) runs in `prod` as a personal AI agent you talk to from Telegram on
the iPhone. The LLM is reached through OpenRouter (OpenAI-compatible, pay per token), so the cluster only
hosts the agent itself; no GPU is involved.

```
iPhone (Telegram) ⇄ Telegram servers ⇄ hermes pod (long polling, outbound only) ⇄ openrouter.ai
```

| File | What it is |
|------|------------|
| `apps/prod/hermes.yml` | ArgoCD Application (project `prod`) |
| `apps/prod/hermes/configmap.yaml` | `config.yaml`: model, provider endpoint, terminal backend |
| `apps/prod/hermes/deployment.yaml` | 1 replica, `Recreate`, non-root (UID 10000), image pinned by digest |
| `apps/prod/hermes/pvc.yaml` | 5 Gi Longhorn volume for `/opt/data` (memories, sessions, skills, logs) |
| `apps/prod/hermes/serviceaccount.yaml` | No API token, no RBAC |
| `apps/prod/hermes/networkpolicy.yaml` | No ingress; egress to cluster DNS + public internet only |

No Service or Ingress: Telegram uses long polling, so nothing needs to reach the pod.

## 1. Create the Telegram bot

1. In Telegram, message **@BotFather**, send `/newbot`, pick a name and username. Copy the **bot token**.
2. Message **@userinfobot** to get your numeric **user ID** (e.g. `123456789`).

## 2. OpenRouter key and model

1. Create a key at <https://openrouter.ai/settings/keys>. Give it a **credit limit** (e.g. $10/month) so a
   runaway agent loop can't drain the account.
2. The model is pinned in `apps/prod/hermes/configmap.yaml` (`model.default`), currently
   `deepseek/deepseek-v4.1-flash-1214` ($0.02 in / $0.10 out per million tokens), the cheapest option that
   passed a tool-calling test. OpenRouter serves it through several third-party providers, which differ per
   request; to control who sees the prompts, restrict providers or disallow providers that train on data
   at <https://openrouter.ai/settings/privacy>. Alternatives: `anthropic/claude-haiku-5.5` ($0.10 / $0.50),
   and for harder tasks `anthropic/claude-sonnet-5.6` ($2 / $10). Ids and prices: <https://openrouter.ai/models>, filtered on
   "Tools". Avoid `openrouter/auto` or any router: a turn routed to a model that writes tool calls as plain
   text makes the agent stop acting.

## 3. Create the Secret (by hand, never in Git)

The repo has no secret manager yet, so this Secret is created once with `kubectl` and is not tracked by
ArgoCD (it is not in any synced path, so `prune` never touches it).

```bash
export KUBECONFIG=clusters/homelab/kubeconfig
read -rs OPENROUTER_API_KEY   # paste the OpenRouter key, Enter (nothing is shown)
read -rs TELEGRAM_BOT_TOKEN   # paste the BotFather token, Enter
kubectl -n prod create secret generic hermes-secrets \
  --from-literal=OPENROUTER_API_KEY="$OPENROUTER_API_KEY" \
  --from-literal=TELEGRAM_BOT_TOKEN="$TELEGRAM_BOT_TOKEN" \
  --from-literal=TELEGRAM_ALLOWED_USERS=123456789
unset OPENROUTER_API_KEY TELEGRAM_BOT_TOKEN
```

`TELEGRAM_ALLOWED_USERS` is mandatory in practice: the agent runs shell commands, and only the IDs listed
there may talk to it (comma-separated for several people). Never set `TELEGRAM_ALLOW_ALL_USERS`.

To rotate a value: delete and recreate the Secret, then `kubectl -n prod rollout restart deploy/hermes`.

## 4. Deploy

Merge to `main`; `apps-prod` picks up `apps/prod/hermes.yml` and ArgoCD syncs it. Then:

```bash
kubectl -n prod get pods -l app.kubernetes.io/name=hermes
kubectl -n prod logs deploy/hermes -f
```

Send your bot a message in Telegram. If the pod is `Pending` / `CreateContainerConfigError`, the Secret is
missing.

## Security model

- **Who can talk to it:** only `TELEGRAM_ALLOWED_USERS`. Anyone else is denied by the gateway.
- **What it can run:** shell commands inside its own container (`terminal.backend: local`), as UID 10000,
  all capabilities dropped, no privilege escalation, no Docker socket.
- **Kubernetes API:** none - dedicated ServiceAccount, token not mounted, no RBAC.
- **Network:** cannot reach other pods, services, the nodes, the Opal, the home LAN or Tailscale; only DNS
  and the public internet. It can still reach anything on the internet, so treat what you send it and what
  it fetches accordingly.
- **Data:** conversations go to OpenRouter and on to the chosen model provider.
- **Cost:** pay per token; the OpenRouter key's credit limit is the hard cap.

## Homepage cards

Homepage's **AI** group shows Hermes' pod status/CPU/memory and an **OpenRouter spend** widget (today,
month, credit left, from `GET https://openrouter.ai/api/v1/key`). The widget reads the key from a separate,
hand-made Secret; Homepage calls OpenRouter server-side, so the key never reaches the browser:

```bash
read -rs OPENROUTER_API_KEY
kubectl -n prod create secret generic homepage-secrets \
  --from-literal=HOMEPAGE_VAR_OPENROUTER_KEY="$OPENROUTER_API_KEY"
unset OPENROUTER_API_KEY
kubectl -n prod rollout restart deploy/homepage
```

## Operations

- **Change the model or config:** edit `configmap.yaml`, merge, then
  `kubectl -n prod rollout restart deploy/hermes` (a ConfigMap change alone does not restart the pod; the
  initContainer copies it onto the volume at start). Edits made inside the pod to `config.yaml` are
  overwritten on the next start.
- **Upgrade:** bump the tag *and* digest in `deployment.yaml` (both containers). Get the digest with
  `docker buildx imagetools inspect nousresearch/hermes-agent:<tag>`.
- **Backups:** everything Hermes remembers is on the `hermes-data` Longhorn volume.
- **No probes:** Hermes documents no health endpoint for gateway-only mode, so there is no liveness probe;
  Kubernetes restarts the container if the process exits.

## Known unknowns (check on first deploy)

- **Non-root start.** The image's entrypoint normally starts as root (s6-overlay) and drops to UID 10000.
  This deployment runs `hermes gateway run` directly as UID 10000 instead. If the logs show permission or
  missing-runtime errors, the fallback is to remove `command:` and the pod-level `runAsNonRoot`/`runAsUser`/
  `runAsGroup` lines so the stock entrypoint runs (it still drops to UID 10000 itself).
- **`key_env` under `model:`** is documented for custom providers; if Hermes reports a missing API key,
  set `HERMES_MODEL_API_KEY` in the Secret as well.
