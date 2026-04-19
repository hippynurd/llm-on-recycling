# Running LLMs on Recycled Hardware: What Actually Works

## TL;DR
If you want useful local AI on cheap hardware, stop fantasizing about giant CPU clusters on gigabit Ethernet. The experiments here showed that a single decent box with enough RAM beats a pile of older boxes for inference, even when the pile has more total memory. Network traffic kills distributed performance long before raw RAM capacity saves you.

If you can add a GPU with enough VRAM, do that. Even a small old GPU changed the experience immediately for small models. CPU-only inference on recycled hardware is real, and 70B was proven, but "works" and "works well" are not the same thing. This document is for people who want the second answer, not the first.

## The Goal
The goal was simple: run serious local AI on hardware most people would throw away or scrap. Not cloud APIs. Not "trust me bro" benchmark screenshots. Real machines, real prompts, real response times, and a hard look at what breaks.

That means being honest about both wins and failures. A 70B model answering on recycled desktops is interesting. Waiting nearly an hour from cold start is also real. A distributed 405B attempt that fits in RAM but still fails to become useful is not a partial success. It is a warning.

## Hardware
Approximate used-market costs below are April 2026 US estimates based on current eBay/refurbished-market snapshots and the actual hardware in this lab. Prices move. The performance lessons do not.

| Machine | Real Specs | Role In These Tests | Approx. Used Cost |
| --- | --- | --- | ---: |
| Mothership | Dell OptiPlex 7040 SFF, Intel Core i5-6500 @ 3.20GHz, 16GB DDR4, no GPU | Control node, orchestration, docs | $80-120 |
| FunkMob node x7 | Dell OptiPlex 7020 SFF, Intel Core i5-4590 @ 3.30GHz, 32GB DDR3, no GPU, gigabit Ethernet | CPU-only cluster nodes | $70-85 each |
| FunkMob 7-node cluster | 7x OptiPlex 7020 above | Main recycled CPU cluster | $490-595 total |
| FM09 | Dell OptiPlex 7090 SFF, Intel Core i5-10505 @ 3.20GHz, 64GB DDR4, no GPU | Best single-node CPU inference box | $260-340 |
| Extended cluster additions | 3x Dell OptiPlex 7090, 64GB DDR4; 1x Dell OptiPlex 7080, 32GB RAM; 1x Dell OptiPlex 7010, 16GB RAM | Temporary expansion for 405B attempt | 7090: $260-340 each; 7080: $280-340; 7010: $40-70 |
| Gaming PC | Dell Inspiron 3668 Tower, Intel Core i7-7700 @ 3.60GHz, 32GB DDR4, NVIDIA GeForce GTX 1050 Ti 4GB VRAM | Small-model GPU baseline | $220-280 complete |

## What We Tried

### exo
`exo` looked attractive because the idea was right: distributed inference across multiple machines, with coordination that could in theory make a pile of cheap hardware act like one larger system.

Why we tried it:
- It targeted distributed inference.
- It looked like a path to make underpowered machines collectively useful.
- At that stage, the cluster story was still open.

The problem was not just setup friction. The deeper problem was architecture. EXO's distributed path was tied to MLX behavior that made sense in Apple Silicon conversations but did not translate cleanly to this x86 CPU lab. The investigation got more precise over time, but the end state did not improve: distributed 70B generation on this hardware did not become viable.

The patch inventory is worth being explicit about because it shows the difference between "we gave up quickly" and "we actually pushed on it." The original rough note says six files. The recorded patch summary shows seven modified source files plus a systemd override. That is what the project notes actually say, so that is what goes here.

Patched source files and what they did:
- `src/exo/main.py`: reduced unnecessary control-plane teardown when the same master remained elected.
- `src/exo/shared/election.py`: reduced election churn and accepted newer clocks without forcing needless campaigns.
- `src/exo/master/placement.py`: forced deterministic node ordering for shard placement during the proof attempt.
- `src/exo/worker/plan.py`: relaxed readiness and group-state gating that was too strict for repeated distributed restarts.
- `src/exo/worker/runner/llm_inference/runner.py`: switched to sequential generation automatically for pipeline communication models.
- `src/exo/worker/runner/llm_inference/batch_generator.py`: disabled distributed pipeline warmup behavior and removed control-plane coordination that obscured the real stall.
- `src/exo/worker/engines/mlx/generator/generate.py`: added a lockstep prefill path and heavy instrumentation around model start, flush, barrier, and decode.

There was also a systemd override to raise file-descriptor limits because earlier runs hit open-file limits.

Honest verdict: dead end for this x86 CPU cluster. The patches helped isolate the failure. They did not make the system useful. That still matters, because a clear dead end is better than a vague maybe.

### llama.cpp RPC
This was the next serious path because `llama.cpp` is real software with a clean single-node story and a simpler operational model than EXO.

What worked:
- `llama.cpp` built successfully on the cluster nodes.
- `rpc-server` built successfully on the worker nodes.
- Single-node serving worked immediately with a small smoke-test model.
- The distributed 70B launch saw all four RPC workers and calculated a valid placement plan.

What did not work:
- The distributed 70B model never reached API-ready state.
- `/health` stayed at `503 Loading model`.
- No actual 70B completion was returned.
- After roughly twenty minutes, it still was not ready.

Honest verdict: better than EXO on x86, but still not good enough for distributed 70B on this network and hardware mix. Keep `llama.cpp` for single-node use. Stop pretending the RPC path was ready for production here.

### distributed-llama — 70B
This is where the cluster finally produced a real result.

What worked:
- A four-node FunkMob topology loaded and answered with `Llama 3.3 70B Instruct Q40`.
- The model generated a complete three-sentence answer.
- The result was documented, repeatable, and not just a partial load or smoke test.

Real benchmark numbers:
- Model: `Llama 3.3 70B Instruct Q40`
- Topology: 4 nodes
- Cold start to successful response: `56m 47s`
- Phase 2 start to successful response: `53m 20s`
- Successful query runtime: `10m 35s`
- Prediction speed: `0.37 tokens/second`
- Evaluation speed: `0.98 tokens/second`

This is the key distinction that people flatten too quickly: the cluster proved that 70B inference on recycled CPU nodes is possible. It did not prove that it is practical for normal use.

Honest verdict: it works, but it is slow. If your goal is to say "we made 70B answer on recycled desktops," this is a win. If your goal is to use a 70B model daily without hating your life, it is not.

### 405B Attempt — The Gigabit Wall
This was the experiment that answered the wrong question in the most useful way.

The expanded cluster had:
- 12 total nodes
- about 464GB of combined RAM
- 7 older 7020 nodes plus temporary newer work machines
- gigabit Ethernet throughout

On paper, this looked promising. The model should fit. That is exactly why this test mattered. It separated "fits in memory" from "can actually infer at a useful speed."

Result:
- `Llama 3.1 405B Instruct Q40` attempt: failed to become useful
- Bottleneck: network bandwidth, not RAM

This is the core lesson. For huge distributed inference, gigabit Ethernet is not a mild inconvenience. It is the wall. More nodes and more RAM do not remove that wall. They just make you hit it with more optimism.

The cost argument also collapses once you price the fix:
- 10GbE switch: roughly `$500-800`
- NICs for the participating nodes: roughly `$350` total in this lab scenario

At that point the "cheap recycled cluster" story stops being cheap. You are spending enough on networking to enter the price range where a single stronger machine with a real GPU is the smarter buy.

Honest verdict: the 405B cluster experiment failed for the exact reason most people underestimate. RAM was not the limit. Gigabit was.

### FM09 Solo
FM09 is the machine that made the cluster story less romantic and more useful.

Specs:
- Dell OptiPlex 7090 SFF
- Intel Core i5-10505
- 64GB DDR4
- no GPU

This box ran 70B locally through `llama.cpp` from shared storage and became the clearest proof point that a single good machine beats a distributed pile for inference on this budget tier.

Real benchmark number used in planning and comparison notes:
- FM09 solo 70B response time: about `2 minutes 37 seconds`

That is dramatically better than the four-node distributed result above. It is not because FM09 is magical. It is because local memory and CPU, even on a modest box, beat pushing giant tensors across gigabit Ethernet between multiple old desktops.

Honest verdict: if you only learn one hardware lesson from this project, learn this one. Buy the best single box you can afford before you build a cluster.

### PRISM VM on Recycled Hardware
This test was useful because it removed one more excuse.

The PRISM VM benchmark on recycled FunkMob hardware recorded:
- Host class: recycled OptiPlex 7020 hardware
- VM RAM: `8GB`
- Model: `llama3.1:8b`
- Prompt: `Hello Iris, are you there?`
- Response time: `163 seconds`
- Speed: about `0.14 tokens/second`

That is already bad. Virtualizing on top of old hardware made it worse, not better. This also helped clarify that nginx was not the main problem. A later direct nginx proxy test returned `HTTP 200` in `157.282 seconds`, which is still awful for interactive use but proves the proxy was not the real bottleneck.

Honest verdict: do not run this kind of interactive LLM workload inside a VM on old office hardware unless you enjoy waiting and disappointment.

### Gaming PC with Budget GPU
This is the section CPU-cluster people usually do not want to hear.

The gaming box was not exotic:
- Dell Inspiron 3668 Tower
- Intel Core i7-7700
- 32GB DDR4
- NVIDIA GeForce GTX 1050 Ti
- 4GB VRAM

Even that small GPU changed the story for small models.

Observed `llama3.2:3b` behavior:
- about `77%` GPU utilization
- about `23%` CPU / `77%` GPU split
- about `2350MB` of `4096MB` VRAM used
- faster than reading speed

That is on a low-end, old, 4GB card. It still beat the feel of CPU-only inference for small models because the GPU was doing the part that matters most.

The limitation is obvious:
- `4GB` VRAM is not enough for serious larger-model work
- the Dell tower's standard PSU limits easy GPU upgrades

What a better GPU would likely achieve:
- A used RTX 3060 12GB is the first obvious "buy this instead" step for this lab.
- It would likely make 7B-class local inference feel normal instead of experimental.
- It would not make 70B magically easy, but it would move the sweet spot hard toward practical daily use.

That last paragraph is inference, not a measured result from this lab.

Honest verdict: GPU wins. Even a weak old GPU was more useful than the cluster for the class of models it could actually fit.

## The Numbers
This is the table that matters more than ideology.

| Setup | Model | Topology | Cold Start / First Response | Throughput | Result |
| --- | --- | --- | --- | --- | --- |
| `llama.cpp` RPC cluster | `Meta-Llama-3.1-70B-Instruct-Q4_K_M` | 1 root + 4 RPC workers | exceeded `20 minutes` and never became ready | not proven | Failed operationally |
| `distributed-llama` cluster | `Llama 3.3 70B Instruct Q40` | 4 nodes | `56m 47s` cold start to response | `0.37 t/s` prediction, `0.98 t/s` eval | Worked, but slow |
| FM09 solo | 70B via `llama.cpp` | 1 node | about `2m 37s` | not recorded in the same note set | Best CPU-only result |
| PRISM VM on FunkMob 7020 | `llama3.1:8b` | VM on recycled host | `163 seconds` to respond to "Hello" | about `0.14 t/s` | Do not do this |
| PRISM through nginx proxy | `llama3.1:8b` | same backend through nginx | `157.282 seconds` | not separately measured | Proxy okay, hardware still too slow |
| Gaming PC + GTX 1050 Ti | `llama3.2:3b` | 1 node with GPU | subjective real-time feel | GPU-driven, faster than reading | Practical for small models |

## Real World Cost Comparison

| Setup | Hardware Cost | AI Performance |
| --- | ---: | --- |
| 7x OptiPlex 7020 cluster | about `$550` | 70B at `0.37 t/s`, nearly an hour cold start |
| Single OptiPlex 7090 64GB | about `$300` | 70B response in about `2m 37s`, faster than cluster |
| Consumer tower + GTX 1050 Ti | about `$250` | 3B-class inference at practical interactive speed |
| Consumer tower + RTX 3060 12GB, estimated | about `$400-500` total used | likely the best price/performance step up for real local use |

## Conclusions

1. Gigabit Ethernet is a hard limit for distributed inference.
2. A single good machine beats a cluster for AI on this budget tier.
3. GPU acceleration beats CPU-only inference even with small VRAM, as long as the model fits.
4. Recycled hardware absolutely works, but only if you respect its limits.
5. The real sweet spot is one decent machine, plenty of RAM, and a used mid-range GPU.

## The Missing Experiment
The obvious missing result is a modern-but-still-cheap GPU baseline on the same philosophy of hardware.

What would likely be most informative:
- OptiPlex-class or consumer tower host
- `32-64GB` RAM
- used RTX 3060 12GB or RTX 3080
- direct `llama.cpp` or Ollama testing on 7B and 13B-class models

What that would probably show:
- 7B becoming genuinely practical
- 13B becoming plausible depending on quantization and context
- a much better user experience per dollar than adding more old CPU nodes

Again, that is inference based on the lab results above, not a measured result from this document set.

If someone wants to contribute useful data, do not send vibes. Send:
- exact machine specs
- exact model and quantization
- prompt text
- first-response time
- tokens/second
- whether it felt usable

That is how people replicate this work without repeating the same confusion.

## What We'd Do Differently
We would stop earlier on cluster fantasies and redirect the money sooner.

Practical version:
- buy one OptiPlex 7090 with 64GB
- add the best used GPU the power supply and case can realistically support
- if the case or PSU blocks that, move to a cheap tower that can take a 3060 cleanly
- keep the old cluster for orchestration, storage, rendering, or experiments, not as the main inference path

Short version: buy a 7090 with 64GB and a used RTX 3060.

That is the honest answer after all of this. The recycled hardware story is real. The cluster hype is mostly not. The point of these experiments is to leave people less ignorant before they spend money.
