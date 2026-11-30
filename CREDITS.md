# Credits

This repo is a Kubernetes/k3s variant of
[MiaAI-Lab/GLM-5.3-Flash-EXL3-2x-DGX-Sparks-TensorFold](https://github.com/MiaAI-Lab/GLM-5.3-Flash-EXL3-2x-DGX-Sparks-TensorFold)
(MIT, Copyright (c) Mia's AI Lab). The TensorFold patches under the upstream
repo's `patches/` directory are build-time and are baked into the serving image;
this chart uses the published image directly.

Upstream credits (see its `CREDITS.md`):

- **Mia's AI Lab** — the TensorFold recipe and EXL3 quantization.
- **incoai** — DFlash2 speculative decoder (`incoai/GLM-5.3-Flash-DFlash2`).
- **ashhart** — TensorFold v0.6.0.
- **BadAd84** — most of the post-v1.10 kernel patches (0098-0108), the spill tier's block layout (0128), and `FILL_ROWS`.
- **Robert Wojciechowski** ([wojo](https://github.com/wojo)) — the spill tier (0088, 0128), conversation continuity
  (0119) and KV sharding (0129).
- **kky42** — the Anthropic stream head's usage (0112) and the unoffered-tool-call report (0115).
- **ahinore** — literal added tokens and the reply's marker tokens (0116, 0117).
- **StrayDragon** — image parts in a Responses `function_call_output` (0109).
- **stevehansen** — the SSE keep-alive (0111, with BadAd84).
- **cawilliamson** — GET and DELETE request bodies (0113).
- **bblicke1** — `/health` and `/metrics` on a broken engine (0118).
- **nanashi66** — the held request's stored-prompt mark (0088, PR #210).
- **RyanLeeUPC** — the fork-point diagnosis behind 0120.
- **robertforbes68**, **abadawe-dev**, **SvangenStudios**, **travellingsoldier85**, **danielbanu**,
  **xiepengqi**, **troshab**, **gulldan** — the issues, reports and pull requests those patches answer.
- **Chris Scott** ([chriswritescode-dev](https://github.com/chriswritescode-dev)) — root commit of the upstream vLLM recipe.

## Dependencies

| Component | Used for | License / source |
| --- | --- | --- |
| [`k3s-io/k3s-ansible`](https://github.com/k3s-io/k3s-ansible) | agent-only node join (`prereq`, `k3s_agent`) | Apache-2.0 |
| [`ansible.posix`](https://github.com/ansible-collections/ansible.posix) | host config modules | GPL-3.0 |
| `ghcr.io/miaai-lab/glm-5.3-flash-exl3-2x-dgx-sparks-tensorfold` | prebuilt serving image | miaai-lab, see image page |
| [NVIDIA k8s-device-plugin](https://github.com/NVIDIA/k8s-device-plugin) | advertises `nvidia.com/gpu` | Apache-2.0 |
| [`Mia-AiLab/GLM-5.3-Flash-EXL3-4bpw-TensorFold`](https://huggingface.co/Mia-AiLab/GLM-5.3-Flash-EXL3-4bpw-TensorFold) | default checkpoint (EXL3 4bpw, ~176 GB) | see model card |
| [`incoai/GLM-5.3-Flash-DFlash2`](https://huggingface.co/incoai/GLM-5.3-Flash-DFlash2) | speculative decoding drafter | see model card |

This repo's own files are MIT (see `LICENSE`).