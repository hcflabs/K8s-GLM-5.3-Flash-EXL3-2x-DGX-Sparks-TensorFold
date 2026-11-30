# Upstream knobs -> chart values

Upstream configures the TensorFold recipe through environment variables in
`start.sh` / `scripts/config.sh`. Each knob below maps to exactly one chart
value.

## Serving and topology

| Upstream knob / flag | Chart value | Default |
| --- | --- | --- |
| `MODEL_ID` | `model.repo` (download: `scripts/prepare-model.sh`) | published checkpoint, or `model.ablitRepo` when `model.ablit: true` |
| `ABLIT` | `model.ablit` (gated; needs `HF_TOKEN` to download) | `false` |
| `SERVED_MODEL_NAME` | `model.servedName` | `GLM-5.3-Flash-EXL3` |
| checkpoint dir | `weights.hostPath.leader` / `.worker` | **required** |
| `DFLASH2_ID` | `model.drafter.repo` + `weights.drafter.hostPath.*` | `incoai/GLM-5.3-Flash-DFlash2` |
| `WORKER_WEIGHTS=nfs` | `weights.nfs.{enabled,server,path}` | off |
| `HEAD_IP` (leader fabric) | `topology.fabric.masterAddr` | **required** |
| `WORKER_IP` (worker fabric) | `topology.fabric.workerAddr` | **required** |
| `CX7_IF` | `topology.fabric.interface` | **required** |
| `CX7_RDMA` | `topology.fabric.rdmaDevice` (comma-separated for both rails of a port) | **required** |
| NCCL GID index | `topology.fabric.gidIndex` | empty (NCCL picks; RoCE gathers use 3) |
| `NCCL_CHANNELS` | `topology.fabric.ncclChannels` | `4` |
| torch distributed port | `topology.fabric.port` | `25000` |
| rank node selection | `topology.rankLabels.*` | `node.tensorfold/rank=leader\|worker` |
| `CONTEXT` | `serving.maxModelLen` | `1048576` |
| `MAX_TOKENS` | `serving.maxTokens` | `32768` |
| `KV` (fp8 / bf16 / int8 / int4) | `serving.kvCacheDtype` | `fp8` |
| `THINKING` | `serving.thinking` | `true` (or `false` with `model.ablit: true`) |
| `VISION` | `serving.vision` | `false` |
| `VISION_URLS` | `serving.visionUrls` (public https media URLs; needs `serving.vision`) | `false` |
| drafter | `serving.speculative.method` (`none` or `auto` to disable, else the mounted drafter is used; `none` needs `parallelRequests: 1`, as upstream's `DRAFTER=mtp` does) | `dflash2` |
| DFlash2 draft count | `serving.speculative.numTokens` (informational; set by the drafter, not a serve flag) | `7` |
| `PARALLEL` | `serving.parallelRequests` | `4` |
| `KERNEL_CACHE` | `kernelCache.hostPath.leader` / `.worker` (a subdirectory per image) | empty (emptyDir: kernels compile on every start) |
| anything else | `serving.extraArgs`, `serving.extraEnv` | empty |

`serve.sh` maps these onto the TensorFold `serve` CLI (`--context`, `--max-tokens`,
`--kv-dtype`, `--drafter`, `--parallel`, `--thinking`/`--no-thinking`, `--vision`,
`--vision-urls`), raises the stack limit to 64 MiB (upstream's `--ulimit stack=67108864`)
and sets `TF_GLM_KV=fp8` for the exact FP8 KV cache (upstream passes it as an env
switch, not a `--kv-dtype` value). It serves the mounted checkpoint and (when a
drafter is configured) the mounted DFlash2 drafter with `HF_HUB_OFFLINE=1`, so no
network is needed at start.

## Ansible inventory <-> chart values

| Inventory var | Chart value |
| --- | --- |
| `gpu_fabric_interface` | `topology.fabric.interface` |
| `gpu_fabric_rdma_device` | `topology.fabric.rdmaDevice` |
| `gpu_fabric_address` (host) | `topology.fabric.masterAddr` (leader) / `workerAddr` (worker), without `/30` |
| `gpu_rank_label_key` + `gpu_rank` | `topology.rankLabels.key` + `.leader`/`.worker` |
| `gpu_models_dir` | parent of `weights.hostPath.*` |
## Recipe tuning (`tuning.env`)

Upstream `scripts/config.sh` exports these `TF_GLM_*` / `TF_ROCE_*` /
`TENSORFOLD_*` settings to both ranks. The image bakes in none of them, and each
patch's own default is mostly off. The chart therefore renders `tuning.env` on
both ranks with the recipe's values. To override one, set its key in
`tuning.env`. To fall back to the patch default, set it to `null`.

| Recipe knob | Env | Chart default |
| --- | --- | --- |
| `DENSE` | `TF_GLM_DENSE` | `q4` |
| `COMM` | `TF_GLM_COMM` | `roce` |
| (fixed) | `TF_ROCE_WAIT_S` | `300` |
| `NUCLEUS_UNION` | `TENSORFOLD_NUCLEUS_UNION` | `1` |
| `DRAFT_POLICY` | `TF_GLM_DFLASH_POLICY` | `fnc7:0.3` |
| `COPY` / `COPY_MAX` | `TF_GLM_COPY_DRAFTS` / `TF_GLM_COPY_MAX` | `1` / `15` |
| `COPY_CODE` | `TF_GLM_WIDE_GRAPHS`, `TF_GLM_COPY_REPLY_MATCH` | `16`, `16` |
| (fixed) | `TF_GLM_MTP` | `auto` |
| `SPLIT` | `TF_GLM_HC_SPLIT`, `TF_GLM_PREFILL_OVERLAP` | `1`, `2` |
| `KDA_CHUNKED` | `TF_GLM_KDA_CHUNKED` | `1` |
| `MULTI_PREFILL` | `TF_GLM_MULTI_PREFILL` | `1` |
| `FILL_BUDGET_MS` / `FILL_DRAFTS` | `TF_GLM_FILL_BUDGET_MS` / `TF_GLM_FILL_DRAFTS` | `200` / `1` |
| `FILL_ROWS` | `TF_GLM_FILL_ROWS` | `2048` (at most `TF_GLM_PREFILL_ROWS`) |
| (fixed) | `TF_GLM_L2PF`, `TF_GLM_EXL3_LOADS` | `1`, `nc` |
| `EXL3_DEC_ORDER` | `TF_GLM_EXL3_DEC_ORDER` | `0` |
| (fixed) | `TF_GLM_MULTI_LONE` | `0` |
| `SHARED_PREFIX` | `TF_GLM_SHARED_PREFIX` | `1` |
| (fixed) | `TF_GLM_CACHE_ENTRIES` | `32` |
| `CACHE_SHARE_PCT` | `TF_GLM_CACHE_SHARE_PCT` | `0` |
| `KEPT_BYTES_GIB` / `KEEP_PER_CHAT` | `TF_GLM_KEPT_BYTES_GIB` / `TF_GLM_KEEP_PER_CHAT` | `0` / `0` |
| `KV_POOL_GIB` | `TF_GLM_CACHE_GIB` | `12.5` |
| (fixed) | `TF_GLM_CLEAR_THINKING` | `0` |
| `EFFORT_TAIL` | `TF_GLM_EFFORT_TAIL` | `0` |
| `DISPLAY_KV_MIB` / `DISPLAY_KV_BACKEND` | `TF_GLM_DISPLAY_KV_MIB` / `TF_GLM_DISPLAY_KV_BACKEND` | `0` / `drm` |
| `SSE_KEEPALIVE_S` | `TENSORFOLD_SSE_KEEPALIVE_S` | `15` (patch 0111; `0` off) |
| `IMAGE_TOKENS` x `MAX_IMAGES` | `TENSORFOLD_GLM_REQUEST_IMAGE_TOKENS` | `102400` (the recipe's derived picture budget; `16384` restores TensorFold's own) |
| (derived) | `TENSORFOLD_VISION_WORKSPACE_MIB` | `1440` (the rows that budget adds, beside TensorFold's 768 MiB) |
| `STREAM_SMOOTH` / `_MS` | `TF_GLM_STREAM_SMOOTH` / `TF_GLM_STREAM_SMOOTH_MS` | `1` / `400` |
| (fixed) | `TENSORFOLD_NO_UPDATE_CHECK` | `1` |

Not carried, because the recipe leaves them unset or off: `MAX_QUEUED`
(`TF_GLM_MAX_QUEUED`, admission at saturation); the spill tier (`SPILL_GIB`
and friends, off by default, and it needs a host directory mounted at `/spill`)
and its newer knobs `TF_GLM_SPILL_QUOTA`, `TF_GLM_SPILL_TURNS` (recipe `4`)
and `TF_GLM_SPILL_RELEASE_MIB` (patches 0088, 0128); `PREFIX_WAIT`
(`TF_GLM_PREFIX_WAIT=0`: a request whose prompt starts with what another
request is still prefilling waits for that state instead, patch 0128 — it changes
admission, so carry it deliberately); and `TF_GLM_KV_SHARD` (patch 0129, off: one Spark holds a
conversation's latent cache, 1.87x the pool at two Sparks, `PARALLEL` above 1).
`TF_GLM_EXIT_ON_BROKEN` (patch 0118, off) is TensorFold's own, not a recipe
setting; the chart's liveness probe covers a broken engine instead.

The chart derives these from `serving.parallelRequests`, as the recipe does,
unless `tuning.env` sets them:

| Env | Value |
| --- | --- |
| `TF_GLM_MULTI_WINDOW` | `32`, or `64` past 4 requests |
| `TF_ROCE_MAX_KB` | `512`, or 16 × the window past 32 rows |
| `MEMORY_RESERVE_GIB` → `TENSORFOLD_MEMORY_RESERVE_GIB` | `14.5`, plus 0.95 for each request past 4, plus 0.04 for each row past 32 |

The reserve is what the pool is sized against: TensorFold takes `MemAvailable`
at start minus `TENSORFOLD_MEMORY_RESERVE_GIB`, capped at `TF_GLM_CACHE_GIB`.
The server then uses about 10 GiB more than its own estimate at a 1M-token
prompt, so the reserve is what sets the lowest free memory on the rank — the
recipe's 14.5 leaves about 4.5 GiB. Raise it if anything else shares the node's
unified memory; the pool shrinks instead.
