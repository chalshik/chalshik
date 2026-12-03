### Hi, I'm Nurmukhammed

I work on LLM inference infrastructure: routing, KV cache, and serving on Kubernetes. Go and Python. Based in Kyrgyzstan.

[chalshik.me](https://chalshik.me)

#### Research

**Open-Loop Turn Release Can Miss Prefix-Cache Collapse: A vLLM Case Study**
Can a short burst of new sessions leave a vLLM server with a cold prefix cache and a backlog after load returns to normal? A study with pre-specified tests on one RTX 3090.
[code](https://github.com/chalshik/aftershock) · [data](https://doi.org/10.5281/zenodo.24478010) · paper (preprint soon)

#### Open source

**[llm-d](https://github.com/llm-d/llm-d)** (CNCF Sandbox): distributed LLM inference on Kubernetes.
I'm part of **[SIG Router](https://github.com/llm-d/llm-d/blob/main/SIGS.md#sig-router-formerly-inference-scheduler)**, where I own work on **[llm-d-router](https://github.com/llm-d/llm-d-router)**, the component that picks a model-server pod for each request.
[My PRs](https://github.com/llm-d/llm-d-router/pulls?q=is%3Apr+author%3Achalshik)

#### Projects

- **[pretending-vllm](https://github.com/chalshik/pretending-vllm)**: a vLLM imitation with mocked GPU and model serving, for running locally
