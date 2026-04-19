# 70B Distributed Inference Proof

Date: 2026-04-04
Stack: `distributed-llama`
Topology: `FunkMob03` root + `FunkMob04-06` workers
Model: `llama3_3_70b_instruct_q40`
Model staging: `/mnt/work/dllama/llama3_3_70b_instruct_q40` on `FunkMob03-06`

Prompt:

> Explain in 3 sentences why distributed AI inference on recycled hardware is significant.

Response:

Distributed AI inference on recycled hardware is significant because it enables the deployment of AI models on a wide range of devices, including older or low-power devices, thereby increasing accessibility and reducing electronic waste. By repurposing existing hardware, this approach also reduces the need for new, resource-intensive devices, contributing to a more sustainable AI ecosystem. Furthermore, distributed AI inference on recycled hardware allows for more efficient use of resources, as AI models can be split across multiple devices, leading to improved performance and reduced latency.

Notes:

- The 70B model loaded successfully across the 4-node topology and generated a complete three-sentence answer.
- The raw CLI output continued past the answer because the generation step budget exceeded the requested response length. The saved response above is the completed answer before that prompt-echo continuation.
