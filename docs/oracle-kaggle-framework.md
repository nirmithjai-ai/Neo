# Oracle + Kaggle model framework

Goal: run your own models. Kaggle trains and fine-tunes them on free GPUs. Oracle Cloud (OCI) serves them 24/7 behind an OpenAI-compatible API.

Done means: `curl https://<oci-host>/v1/chat/completions` answers from a model you fine-tuned on Kaggle.

## Facts this plan is sized on (checked 2026-12-19)

- OCI Always Free Arm (VM.Standard.A1.Flex): 1,500 OCPU hours and 9,000 GB hours per month. That is 2 OCPU and 12 GB RAM running all month. Source: Oracle "Always Free Resources" doc. Older pages still say 4 OCPU / 24 GB; that limit is gone.
- OCI free tier has no GPU. CPU inference only. Fits models up to about 8B parameters at 4-bit quantization (about 5 GB each).
- Kaggle: about 30 GPU hours per week, floating. Sessions cap at 9 to 12 hours. Check the real quota in Kaggle account settings.

## Architecture

```
Kaggle notebook (GPU)                 OCI A1 VM (2 OCPU / 12 GB, always on)
  fine-tune (LoRA/QLoRA)                Ollama  (serves GGUF models)
  merge + quantize to GGUF  ──push──>   Caddy   (HTTPS + API key)
  push as Kaggle Model                  sync job (pulls new model versions)
```

Model hand-off: Kaggle Models (private). The OCI VM pulls new versions with the Kaggle CLI.

## Agent swarm

Each agent gets one bounded job and one check.

| Agent | Job | Check (pass looks like) |
|---|---|---|
| 1. OCI infra | VCN, subnet, security list (22, 443), A1 VM 2 OCPU / 12 GB, Ubuntu 24.04 arm64 | `ssh` works, `nproc` = 2 |
| 2. Serving | Install Ollama, pull a base model, Caddy with API key | `curl /v1/models` from outside lists the model |
| 3. Kaggle pipeline | Notebook template: load base, QLoRA train, merge, GGUF quantize, push Kaggle Model | Notebook run ends "COMPLETE", model version visible via `kaggle models` |
| 4. Sync | systemd timer on VM pulls newest Kaggle Model version, `ollama create` | New version answers on the API within one timer cycle |
| 5. Review | Read all scripts, check secrets, firewall, cost | No secret in git, only ports 22/443 open, free-tier shapes only |

Agents 1 and 3 run in parallel. Agent 2 waits for 1. Agent 4 waits for 2 and 3. Agent 5 runs last.

## Access needed (never paste passwords in chat)

- Kaggle: API token, added through the secure credential form in this session. Kaggle account, Settings, API, "Create New Token".
- OCI: the API needs a signing key inside the machine, so the credential form cannot carry it. Use one of these:
  1. OCI Cloud Shell (recommended). It is already signed in. You paste one command that runs the bootstrap script from this repo.
  2. Connect your own computer to this session with an OCI CLI that is already configured.

## Rules

- Free-tier shapes only. Budget alert at $1 on the OCI account.
- No secrets in git. API keys live in OCI Vault or `/etc/neo/*.env` with mode 600.
- API is HTTPS with a bearer key. Port 11434 is never public.
