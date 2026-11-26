### Hi, I'm Nurmukhammed

I work on LLM inference infrastructure: routing, KV cache, and serving on Kubernetes. Go and Python. Based in Kyrgyzstan.

[chalshik.me](https://chalshik.me)

#### Research

**Open-Loop Turn Release Can Miss Prefix-Cache Collapse: A vLLM Case Study**
Can a short burst of new sessions leave a vLLM server with a cold prefix cache and a backlog after load returns to normal? A study with pre-specified tests on one RTX 3090.
[code](https://github.com/chalshik/aftershock) · [data](https://doi.org/10.5281/zenodo.24478010) · paper (preprint soon)

#### Open source

**[llm-d](https://github.com/llm-d/llm-d)** (CNCF Sandbox): distributed LLM inference on Kubernetes.
Contributor to **[llm-d-router](https://github.com/llm-d/llm-d-router)**, the component that picks a model-server pod for each request.
[All my PRs](https://github.com/llm-d/llm-d-router/pulls?q=is%3Apr+author%3Achalshik)

- Request-path correctness: stream completion in the P/D coordinator ([#4453](https://github.com/llm-d/llm-d-router/pull/4453)), flow-control state cleanup ([#4437](https://github.com/llm-d/llm-d-router/pull/4437))
- Metrics accuracy: KV cache gauge precision ([#4446](https://github.com/llm-d/llm-d-router/pull/4446)), GPU telemetry sample matching ([#4444](https://github.com/llm-d/llm-d-router/pull/4444))
- Hot-path performance: KV cache lookup tracing ([#4447](https://github.com/llm-d/llm-d-router/pull/4447))
- CI: fixed a race in the merge-queue automation that kept approved PRs from merging ([#4514](https://github.com/llm-d/llm-d-router/pull/4514))

#### Projects

- **[pretending-vllm](https://github.com/chalshik/pretending-vllm)**: a vLLM imitation with mocked GPU and model serving, for running locally
- **[Cairn](https://github.com/chalshik/Cairn)**: an MCP server that turns careers pages into structured job data
