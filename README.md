# Regis David Souza Mesquita · RDSM

I’m an inference engineer based in Dublin. I build and run systems that keep AI models responsive as demand shifts between regions. I use that infrastructure to train, evaluate and deploy models.

I also manage swarms of AI agents and build the tools they use, from MCP servers to automated evaluations. My background spans engineering and management in telecom, industrial automation, consulting, government and nonprofits.

[About](https://about.rdsm.dev) · [Hugging Face](https://huggingface.co/rdsm) · [LinkedIn](https://www.linkedin.com/in/regismesquita) · [X](https://x.com/das_rdsm)

## Inference engineering

- **Model and serving stack optimization** — I continually evaluate new workloads and tune both the models and the serving stack, from inference engines to caching and routing. My goal is to maximize profitability while meeting customers’ expectations for speed, reliability and response quality.
- **Model serving** — I manage global fleets of NVIDIA B300 GPUs and optimize model inference daily with vLLM and SGLang.
- **Benchmarking and evaluation design** — I design benchmarks that reflect each workload and compare latency, throughput and cost per request across serving configurations. I also test whether the model’s answers meet the needs of that use case.
- **Distributed KV caching** — I use Mooncake with RDMA to share KV cache across GPU servers. Reusing prompt computations helps increase throughput and lower latency. It also reduces GPU cost per request.
- **Traffic routing** — I build proxies that move requests between regions while keeping cache hit rates high and response times consistent.
- **Custom stacks for new serving modalities** — At Telnyx, I designed and implemented the Decision Models API.
- **Executive reporting** — I build executive Grafana dashboards that help leadership track the performance of our inference services.
- **Agentic security** — I use AI agents for red teaming and blue teaming to test defenses and improve how teams detect and respond to threats.

## Model training and evaluation

I build benchmarks for specific tasks. For coding agents, I measure both task completion and how the agent uses tools. For dictation, I check whether the cleaned transcript preserves the speaker’s meaning.

### Training with agent swarms

I set up autonomous reinforcement learning runs for coding agents and published the resulting models. For Inkling, the swarm built Docker tasks, compared training methods, reviewed code and evaluations over eight rounds, and selected a checkpoint. I released the [LoRA adapter](https://huggingface.co/rdsm/inkling_hermes_tune-inkling-2-mini-rl-lora), merged weights and quantized builds.

**[Inkling 2 Mini for Hermes](https://huggingface.co/rdsm/inkling_hermes_tune-inkling-2-mini-rl-merged) · Can a model learn to use structured tools instead of shell commands?**  
On 30 held-out tasks, the tool-use score rose from 28.1% to 97.0%. The base model passed 118 of 120 attempts and the fine-tune passed 117. The biggest change was how the agent worked.

**[Qwen4 35B Terminal Hermes](https://huggingface.co/collections/rdsm/qwen4-35b-hermes-rl-v2-terminal-hermes) · Does more reasoning help on longer tasks?**  
The [FP8 evaluation](https://huggingface.co/rdsm/qwen4_hermes_tune-qwen4-35b-a3b-rl-v2-merged) reports 89/106 for v2 and 87/106 for v1. Both solved 34/42 held-out tasks. I also published [GGUF builds for llama.cpp](https://huggingface.co/rdsm/qwen4-35b-gguf-terminal-hermes) and [MLX builds for Apple Silicon](https://huggingface.co/rdsm/qwen4-35b-mlx-oq4e-terminal-hermes).

## Model specialization and dataset creation

**[Voice dictation](https://huggingface.co/collections/rdsm/parakeet-fullft)**  
I fine-tuned LFM2.5, SmolLM2 and Qwen3.5 to clean up speech-to-text output in voice dictation software. I created a dataset of [108,276 transcript pairs](https://huggingface.co/datasets/rdsm/parakeet-stt-redone) by relabeling existing transcripts for punctuation, paragraph breaks and filler removal.

On 100 held-out pairs, the [LFM2.5 model](https://huggingface.co/rdsm/LFM2.5-350M-Base-parakeet-150k-FullFT) scored 72% for semantic agreement and 44% for exact text matches.

**[QwenPhi vocabulary transplant](https://huggingface.co/rdsm/QwenPhi-4-0.5B-Draft)**  
I paired existing prompts with Phi-4 responses to create and publish a training dataset of [19,960 examples](https://huggingface.co/datasets/rdsm/phi4-conversations). I transplanted Phi-4’s vocabulary into Qwen2.5-0.5B-Instruct and used the dataset to test whether fine-tuning could help the smaller model predict Phi-4’s next tokens for speculative decoding.

## Open-source work

Most of my engineering work is internal to my company, so I can’t share it publicly. These contributions and personal projects represent a small part of what I do.

### Contributions to third-party projects

| Project | Merged change |
| --- | --- |
| [LiteLLM](https://github.com/BerriAI/litellm/pull/7079) | Added Ollama’s `keep_alive` setting so applications can control how long a model stays loaded between chat requests. |
| OpenHands | Enabled [function calling for Groq-hosted Kimi K2](https://github.com/OpenHands/OpenHands/pull/9759) and [a fallback to GitHub’s workflow token](https://github.com/OpenHands/OpenHands/pull/5278) for the resolver. |
| [GPT Researcher](https://github.com/assafelovic/gpt-researcher/pull/1144) | Added o3-mini support, including handling reasoning effort in place of temperature. |
| [MacAI](https://github.com/Renset/macai/pull/34) | Added support for citations in Perplexity responses. |

### Personal projects

- **[MCP ↔ A2A](https://github.com/regismesquita/MCP_A2A)** — I built a Python bridge that lets an MCP client register A2A servers, discover agents and call them by name.
- **[TimeTagger MCP](https://github.com/regismesquita/timetagger-mcp)** — I built a FastMCP server so an assistant can start and stop timers, update records and summarize time by tag.
- **[Ollama proxy](https://github.com/regismesquita/ollama_proxy)** — A personal Go adapter that lets Ollama clients use OpenAI-compatible endpoints, including streaming chat.
- **[mlx-tb-moe](https://github.com/regismesquita/mlx-tb-moe)** — An agent-built experiment comparing how to split a 748B model’s weights between local storage and a second Mac over Thunderbolt. [Benchmark report](https://github.com/regismesquita/mlx-tb-moe/blob/main/docs/BENCHMARK_RESULTS.md)
