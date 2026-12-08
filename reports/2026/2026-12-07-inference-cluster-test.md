# [dom2] after action report for new inference cluster test

I built this cluster to answer a practical question: can a handful of older GPUs behave like one useful local inference system, rather than three unrelated machines each serving whatever happens to fit locally?

The immediate motivation came from Erebos. Its first working provider path uses one Ollama endpoint, which is a reasonable starting point but does not provide a way to distribute one inference workload across several GPU-bearing machines. The separate llama.cpp experiment was intended to solve that missing capability.

## Architecture

The architecture is deliberately split into two layers:

- `llama-swap` provides one OpenAI-compatible gateway and handles model selection and lifecycle.
- llama.cpp RPC lets a single model server distribute model work across several workers.

The three-machine topology is:

- **Haphaestus:** B450 system with a Ryzen 7 1700X; gateway/orchestrator plus two local GPUs. The original pair was a GTX 1050 Ti and GTX 1650 Super. The 1050 Ti was later replaced by a GTX 1080.
- **Hecate:** first-generation Zen Threadripper 1900X system with a single GTX 1080 acting as a remote RPC worker.
- **Sisyphus:** Lenovo ThinkPad P71 mobile workstation with an MXM Quadro P3000 and 6 GiB of VRAM, also acting as a remote RPC worker.

That gives the system four GPUs across three very different platforms:

```text
Haphaestus:
  GTX 1080 + GTX 1650 Super
  local worker and gateway

Hecate:
  GTX 1080
  remote RPC worker

Sisyphus:
  Quadro P3000, 6 GiB, MXM
  remote RPC worker
```

The cluster combines two GPU generations: Pascal hardware—the GTX 1050 Ti, both GTX 1080s, and the Quadro P3000—and Turing hardware—the GTX 1650 Super. They are not interchangeable, but the generation mix itself was not the failure. The original GTX 1050 Ti had only 4 GiB and was the limiting device in the first layout. The Quadro P3000 had 6 GiB and a larger compute/memory envelope, so it could successfully carry its assigned portion of the workload. The distributed split also does not require every worker to carry the same amount of model state.

## Confirmed bring-up results

The first checks were slightly misleading because the roles were easy to conflate. llama-swap belongs on Haphaestus; Hecate and Sisyphus are RPC workers. Checking for llama-swap on Hecate therefore produced a false lead. Hecate’s worker was also initially installed but stopped, while Sisyphus’s worker was already active.

There was a separate Erebos/Ollama discovery problem as well. Sisyphus’s Ollama service was listening correctly and worked locally, but requests from another machine timed out because the host firewall was blocking that traffic. That was a firewall issue, not an Ollama bind-address or service-discovery problem. It was useful to keep that investigation separate from the llama.cpp cluster, since the two paths have different failure modes.

Once the worker services were active, llama-swap could see all three configured model aliases:

- `code-assistant-v2` — custom DeepSeek Coder V2 Lite GGUF
- `reasoning-qwen3-claude` — custom Qwen3 14B reasoning GGUF
- `creative-gemma4-opus` — custom Gemma-derived GGUF

The initial DeepSeek request failed with HTTP 500, but the failure was not caused by model discovery, routing, or RPC reachability. The logs showed that the request reached llama-swap, contacted the remote workers, and began loading model state. It failed later while allocating the runtime compute buffers.

The decisive error was a CUDA allocation failure of approximately 316 MiB. At that point, the 4 GiB GTX 1050 Ti was occupying the CUDA0 position and could not reserve the additional workspace required for the configured context size.

The Quadro P3000’s successful participation does not contradict that diagnosis. It was a different device with 6 GiB of VRAM and was assigned a different slice of the distributed workload. “Same Pascal generation” did not mean “same usable capacity.” The 1050 Ti had less room for the final compute-buffer allocation and was in the position where that allocation was required.

The repeated RPC connections were real model-load activity, not evidence that the workers were unreachable. Tokenizer warnings appeared in the same logs, but they were not the cause of the failed request.

The hardware fix was straightforward: replace the GTX 1050 Ti with the GTX 1080 and leave the GTX 1650 Super handling the display. After the replacement, the GTX 1080 became the primary compute device and the same distributed configuration was tested again.

The result was the first complete end-to-end inference request:

- the client reached llama-swap;
- llama-swap launched the model;
- the local worker participated;
- the Hecate worker participated;
- the Sisyphus worker participated;
- the request completed successfully.

The successful DeepSeek request generated a short response at approximately 30.7 tokens per second. GPU snapshots showed substantial model allocation on all four GPUs—roughly 16 GiB resident across the cluster—confirming that this was genuine distributed execution rather than a gateway merely proxying a model loaded on one host.

The machine-level distribution was relative rather than equal in absolute GiB. Each machine carried roughly 35–55% of its total VRAM, with the less capable machines closer to the 35% end of that range. The Threadripper system carried slightly more than 55% of its available VRAM. That is a more useful description of the balancing behavior than simply saying that every worker received the same amount: the allocation respected the different capacities of the participating machines.

## Custom-model tests

The other two custom models were then tested through the same gateway.

Qwen loaded across the distributed pool and produced the intended reasoning-oriented behavior. It selected Apollo and attempted to satisfy the request for three genuinely distinct facts by separating divine ability, heroic association, and musical or craft knowledge. However, the response ended with `finish_reason: length`. The 300-token budget was consumed partly by reasoning content before the visible answer could finish.

That was a test-budget problem, not a cluster failure. It also exposed an important quality issue: the model produced at least one questionable factual claim. The custom voice and reasoning structure were promising, but mannerism is not the same thing as factual reliability.

Gemma also loaded successfully through the distributed pool and returned a complete response with a normal stop condition. It followed the requested format cleanly, stayed concise, and had a more polished editorial tone. Its performance was slower than DeepSeek’s—approximately 8.25 generated tokens per second—but the model fit and ran successfully.

The Gemma result also reinforced the distinction between instruction-following and factual accuracy. Some historical claims were presented too confidently or without enough precision. The model behaved well stylistically, but it still needs a separate factuality evaluation.

All three configured aliases therefore passed the basic distributed inference test:

```text
DeepSeek  → loaded and completed successfully
Qwen      → loaded and produced reasoning-oriented output
Gemma     → loaded and produced complete formatted output
```

The current lifecycle is exclusive rather than concurrent. One model remains warm while the other aliases are unloaded. Requesting a different model causes the current allocation to be reclaimed and the new model to be distributed across the worker pool. That explains the model-switch delay and means the current system should be thought of as one large active model at a time, not three simultaneously resident models.

## What the custom-model tests do—and do not—establish

The three Ollama Modelfiles mainly define the base GGUF, context length, sampling defaults, stop tokens, and—where applicable—chat-template behavior. They do not contain the persona prompts that would fully explain the Claude-like behavior.

The behavior therefore appears to come primarily from the GGUFs themselves, their conversion or tuning process, embedded chat metadata, and llama.cpp’s runtime handling. The llama-swap tests did not directly reproduce the Ollama Modelfile environment: the Modelfiles specified a larger context, while the distributed runtime used a smaller test context, and the requests supplied their own temperature and token limits.

That distinction matters. A successful runtime test proves that the deployed GGUF works through llama.cpp and RPC. It does not yet prove that the Ollama wrapper, standalone templates, and llama.cpp runtime are behaviorally identical.

## Lessons learned

- A model catalog only proves that an alias is known. It does not prove that the model can load.
- RPC connectivity only proves that workers can be contacted. It does not prove that the model can allocate and execute successfully.
- GPU generation is not the same as GPU capacity. The 4 GiB GTX 1050 Ti and 6 GiB Quadro P3000 were both Pascal-era cards, but the P3000 had enough room for its assigned work while the 1050 Ti could not reserve the final compute workspace.
- Mixed GPU generations can work together. This cluster combined Pascal cards with a Turing GTX 1650 Super; the relevant constraint was per-device capacity and placement, not the fact that the cards came from two generations.
- The physical host matters. A Lenovo P71 with an MXM Quadro, a Threadripper workstation with one GTX 1080, and a Ryzen/B450 system with two desktop GPUs are different classes of worker even when they participate in the same RPC pool.
- “Fits in total VRAM” is not enough. Per-device workspace requirements and device placement matter.
- Replacing one small GPU solved the failure without changing the model or the distributed architecture.
- Persistent VRAM allocations after a request are useful evidence that the model really remained resident across the worker pool.
- The distributed load was relative to each machine’s capacity: roughly 35–55% of total VRAM per machine, with the less capable machines nearer 35% and the Threadripper system slightly above 55%.
- Logs, model-status output, request timings, and GPU snapshots each answer different questions. None is sufficient by itself.
- A model can follow a requested voice and structure while still making questionable factual claims.
- Requiring every worker to be identical is unnecessary, but routing must account for each device’s memory and compute envelope.
- A working distributed backend does not automatically provide concurrency, fast model switching, or fair comparison between model variants.

## Future work

The next useful tests are controlled rather than architectural:

- benchmark all three models with the same context, sampling, prompt, and output budget;
- inspect GGUF metadata to determine which templates and behavior are embedded;
- evaluate factual reliability separately from voice and instruction-following;
- measure model-switch time and the cost of reclaiming one allocation before loading another;
- determine whether any useful concurrency is possible under the current memory envelope;
- capture repeatable per-worker utilization and latency measurements;
- build an Erebos `openai_compat` nodule for the OpenAI-compatible endpoint exposed by llama-swap;
- run that Erebos integration test from a different machine, rather than testing only from the cluster gateway host;
- keep the existing Ollama provider as one single nodule pointing to one Ollama endpoint for now;
- implement the compatible-endpoint nodule once, with separate configured endpoint instances and explicit capability flags;
- begin with the llama-swap capabilities that are actually verified—model listing and chat completions—then add streaming, tools, embeddings, Responses-style APIs, or reasoning metadata only as separate dialects or adapters when their semantics require it;
- avoid turning “OpenAI-compatible” into an abstraction that silently assumes every endpoint behaves identically;
- connect Erebos to the distributed provider path while preserving explicit privacy and capability-routing rules;
- harden the gateway before exposing it beyond the trusted test environment.

The main result is confirmed: the cluster is not merely provisioned. It completed real distributed inference across three machines and four GPUs, and the original failure was traced to a specific per-device memory bottleneck rather than a mysterious RPC or networking problem.
