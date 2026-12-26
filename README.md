<img width="100%" src="./assets/andy.svg" alt="Tianxiao Cai — AI Infrastructure · LLM Inference · Agent Systems">

I build tools for running coding agents across machines. On the inference side, I work on how models share KV cache pages, move data between GPUs, and batch requests efficiently.

## [swag](https://github.com/Andy-swag/swag) · A control deck for coding agents

With **swag**, you can start a task on a remote machine, check in from your phone, and resume it from your laptop. One Go binary runs the scheduler, web UI, and SQLite store. Workers connect back to the hub over outbound tunnels.

[Explore swag ↗](https://andy-swag.github.io/swag/) &nbsp; · &nbsp; [Source code](https://github.com/Andy-swag/swag) &nbsp; · &nbsp; [Architecture](https://github.com/Andy-swag/swag#architecture)

## Selected pull requests

| Project | What I worked on |
| :--- | :--- |
| **vLLM** | [Share full-state KV pages across packed reads in NemotronForDecision](https://github.com/vllm-project/vllm/pull/77866) |
| **SGLang** | [Test how draft KV data is packed on GPU for disaggregated serving](https://github.com/sgl-project/sglang/pull/60563) |
| **vLLM Ascend** | [Register the stair policy for expert load balancing and set the NPU backend](https://github.com/vllm-project/vllm-ascend/pull/28440) |
| **PaddleX** | OCR pipeline · [Group by tensor shape](https://github.com/PaddlePaddle/PaddleX/pull/5225) → [Batch crops across images](https://github.com/PaddlePaddle/PaddleX/pull/5224) → [Reuse CTC argmax indices](https://github.com/PaddlePaddle/PaddleX/pull/5223) |

[All pull requests, latest activity first →](https://github.com/search?q=author%3AAndy-swag+is%3Apr+sort%3Aupdated-desc&type=pullrequests)
