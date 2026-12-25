### Hi, I'm Nurmukhammed

I work on LLM inference infrastructure: routing, KV cache, and serving on Kubernetes. Go and Python. Based in Kyrgyzstan.

[chalshik.me](https://chalshik.me)

#### Research

**Short Prompts, Still Trapped: A Metastable Prefix-Cache Failure in vLLM**
Can a short burst of new sessions leave a vLLM server with a cold prefix cache and a backlog after load returns to normal? A study with pre-specified tests on one RTX 3090.
[paper](https://arxiv.org/abs/2612.37815) · [code](https://github.com/chalshik/aftershock) · [data](https://doi.org/10.5281/zenodo.24478010)

**GPU allocation quality in Kubernetes Dynamic Resource Allocation (DRA)**
How much GPU capacity does device-blind scheduling cost, and when does a device-aware node score help or hurt? A simulation study on the Alibaba GPU trace. Paper in preparation.
[code and data](https://github.com/chalshik/dra-allocation-quality)

#### Open source

**[llm-d](https://github.com/llm-d/llm-d)** (CNCF Sandbox): distributed LLM inference on Kubernetes.
I contribute to **[llm-d-router](https://github.com/llm-d/llm-d-router)**, the component that picks a model-server pod for each request, and take part in **[SIG Router](https://github.com/llm-d/llm-d/blob/main/SIGS.md#sig-router-formerly-inference-scheduler)**.
I work on the disaggregated-serving coordinator and sidecar (prefill/decode handoff, NIXL and SGLang transfer paths), the endpoint picker, flow control, and KV-cache indexing, and I review pull requests in those areas.
[My PRs](https://github.com/llm-d/llm-d-router/pulls?q=is%3Apr+author%3Achalshik) · [My reviews](https://github.com/llm-d/llm-d-router/pulls?q=is%3Apr+reviewed-by%3Achalshik+-author%3Achalshik)

I also contribute to **[llm-d-inference-sim](https://github.com/llm-d/llm-d-inference-sim)**, a vLLM simulator that needs no GPU: data-parallel ranks behind one port, KV leases for remote prefill, and vLLM and SGLang metrics.
[My PRs](https://github.com/llm-d/llm-d-inference-sim/pulls?q=is%3Apr+author%3Achalshik)

#### Projects

- **[pretending-vllm](https://github.com/chalshik/pretending-vllm)**: a vLLM imitation with mocked GPU and model serving, for running locally
