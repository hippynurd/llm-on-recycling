# 70B Distributed Inference Benchmark

Date: 2026-04-08
Cluster: `FunkMob`
Stack: `distributed-llama`
Topology: `FunkMob03` root + `FunkMob04-06` workers
Model: `llama3_3_70b_instruct_q40`

## Hardware Configuration

- `FunkMob03-07` use rebuilt storage with `sdb1` formatted `ext4` and mounted at `/mnt/work`
- `FunkMob03-07 /dev/sdb`: `SAMSUNG SM841 128GB`
- all nodes retain rebuilt `sda` boot/media drives from the April 8 rebuild baseline

## Phase 1 Workload Setup

Playbooks run in order:

1. `ansible-playbook /root/mothership-setup/ansible/funkmob-ollama-setup.yml`
2. `ansible-playbook /root/mothership-setup/ansible/expose-ollama-funkmob01.yml`
3. `ansible-playbook /root/mothership-setup/ansible/funkmob-workers.yml`

Timing:

- start: `2026-04-08 11:25:04 PDT` (`1775672704`)
- end: `2026-04-08 11:26:10 PDT` (`1775672770`)
- duration: `1m 06s`

Verification result:

- `ollama` on `FunkMob01`: `FAILED`
- `celery-worker` on all nodes: `FAILED`

Observed failures:

- `ollama.service` points at missing `/usr/local/bin/ollama`
- `celery-worker.service` crashes loading `/opt/homelab-tasks/tasks.py` because `youtube_miner` is missing

## Phase 2 AI Factory Setup

Timing:

- phase start: `2026-04-08 11:28:31 PDT` (`1775672911`)

### distributed-llama Install

- initial state on `FunkMob03-07`: not installed
- action: cloned `https://github.com/b4rtaz/distributed-llama.git`
- action: built `dllama` on `FunkMob03-07`
- result: `INSTALLED`

Note:

- `make -j4` does not build this repo on the current commit because the default target is `clean`
- working build command was `make dllama -j4`

### Root Model Download on `FunkMob03`

- start: `2026-04-08 11:29:32 PDT` (`1775672972`)
- end: `2026-04-08 11:45:33 PDT` (`1775673933`)
- duration: `16m 01s`

Downloaded files:

- `/mnt/work/llama3_3_70b_instruct_q40/dllama_model_llama3_3_70b_instruct_q40.m`
- `/mnt/work/llama3_3_70b_instruct_q40/dllama_tokenizer_llama3_3_70b_instruct_q40.t`

### Copy to Worker Nodes

Shared copy start:

- `2026-04-08 11:39:47 PDT` (`1775673987`)

Per-node copy completion:

| Node | End Time | Epoch | Duration |
| --- | --- | ---: | ---: |
| `FunkMob06` | `2026-04-08 11:54:59 PDT` | `1775674899` | `15m 12s` |
| `FunkMob05` | `2026-04-08 11:58:36 PDT` | `1775675076` | `18m 09s` |
| `FunkMob04` | `2026-04-08 11:59:01 PDT` | `1775675101` | `18m 34s` |

Result:

- `/mnt/work/llama3_3_70b_instruct_q40` present on `FunkMob03-06`

## Phase 3 70B Inference

### Worker Startup

- worker start: `2026-04-08 11:45:22 PDT` (`1775675122`)
- workers listening by: `2026-04-08 11:45:38 PDT` (`1775675138`)
- worker ready time: `16s`

### Inference Attempts

Attempt 1:

- time: `2026-04-08 11:45:45 PDT` (`1775675145`)
- result: failed
- cause: user-specified `--model /mnt/work/llama3_3_70b_instruct_q40` points at a directory; current `dllama` expects the `.m` file and returned `Cannot read magic value`

Attempt 2:

- start: `2026-04-08 11:45:51 PDT` (`1775675151`)
- end: `2026-04-08 11:51:07 PDT` (`1775675467`)
- duration: `5m 16s`
- result: failed after full weight load
- cause: current `dllama` also requires explicit `--steps`

Attempt 3, successful:

- start: `2026-04-08 11:51:16 PDT` (`1775675476`)
- end: `2026-04-08 12:01:51 PDT` (`1775676111`)
- duration: `10m 35s`

Runtime summary from `dllama`:

- evaluation: `16` tokens at `0.98 tokens/s`
- prediction: `112` tokens at `0.37 tokens/s`
- memory reported: `14044 MB`

Actual three-sentence response:

> Distributed AI inference on recycled hardware is significant because it enables the deployment of AI models in resource-constrained environments where traditional computing infrastructure may not be feasible. By repurposing existing hardware, it also promotes sustainability and reduces electronic waste, aligning with the growing demand for environmentally responsible technologies. Furthermore, this approach can democratize access to AI capabilities, allowing organizations and individuals with limited resources to leverage AI for various applications, from edge computing to IoT devices.

Note:

- the CLI continued generating past the requested answer because `dllama inference` streams until the configured step budget is exhausted
- the response above is the completed three-sentence answer before that continuation

## Timing Summary

| Item | Duration |
| --- | ---: |
| Phase 1 workload setup | `1m 06s` |
| Root model download on `FunkMob03` | `16m 01s` |
| Copy to `FunkMob04` | `18m 34s` |
| Copy to `FunkMob05` | `18m 09s` |
| Copy to `FunkMob06` | `15m 12s` |
| Workers ready time | `16s` |
| Successful query runtime | `10m 35s` |
| Phase 2 start to successful response | `53m 20s` |
| Phase 1 start to successful response | `56m 47s` |

## Comparison To Previous Run

Reference files:

- `/vault/pve-media/projects/llama-experiment/70b-proof.md`
- raw prior log: `/vault/pve-media/projects/llama-experiment/70b-distributed-proof-20260404-120505.log`

What is directly comparable:

- prior 70B download: `17m 19s` (`2026-04-04 12:05:15` to `12:22:34`)
- current 70B download: `16m 01s`
- improvement: `1m 18s` faster on the rebuilt cluster

What is not directly comparable:

- the previous proof summary did not record worker-ready time, per-node copy time, or end-to-end response time
- overall improvement for full cold start to response is therefore `UNKNOWN`

## Outcome

- workload playbooks: `FAILED` verification
- distributed-llama install: `NEEDED BUILD`
- 70B model staging: `SUCCESS`
- 4-node distributed 70B inference: `SUCCESS`

## End Report

- `PHASE 1 workloads: FAILED`
- `distributed-llama: NEEDED BUILD`
- `Model copy time: FM03 download 16m 01s; FM04 18m 34s; FM05 18m 09s; FM06 15m 12s`
- `Workers ready: 16s`
- `Query response time: 10m 35s`
- `Total cold start to response: 56m 47s`
- `Improvement over previous run: UNKNOWN overall; YES for model download (-1m 18s)`
- `RESPONSE: Distributed AI inference on recycled hardware is significant because it enables the deployment of AI models in resource-constrained environments where traditional computing infrastructure may not be feasible. By repurposing existing hardware, it also promotes sustainability and reduces electronic waste, aligning with the growing demand for environmentally responsible technologies. Furthermore, this approach can democratize access to AI capabilities, allowing organizations and individuals with limited resources to leverage AI for various applications, from edge computing to IoT devices.`
- `Issues encountered: workload services broken after playbooks; current dllama CLI required explicit model file, tokenizer path, buffer-float type, space-separated worker list, and --steps`
