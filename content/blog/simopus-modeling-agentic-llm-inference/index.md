---
title: "SimOpus: Modeling Agentic LLM Inference Performance on AMD GPUs"
summary: "A forwarded AMD technical article on SimOpus: CPU-side modeling of agentic LLM inference performance on AMD GPUs using measured execution costs."
date: 2026-12-15T00:00:00+08:00
authors:
  - me
tags:
  - AI Systems
  - LLM Inference
  - Agentic AI
  - AMD
  - Performance Modeling
draft: false
toc: true
stats:
  enable: true
  views_key: jeffxing-simopus-blog-views
image:
  caption: "SimOpus models agentic LLM inference performance on AMD GPUs."
  focal_point: Center
  placement: 1
  alt_text: "SimOpus header image from the AMD technical article."
---

> **Forwarded post.** This page reprints the AMD Developer technical article
> [*SimOpus: Modeling Agentic LLM Inference Performance on AMD GPUs*](https://www.amd.com/en/developer/resources/technical-articles/2026/simopus-modeling-agentic-llm-inference-performance-on-amd-gpus.html)
> (published Dec 15, 2026). Please prefer the
> [original AMD article](https://www.amd.com/en/developer/resources/technical-articles/2026/simopus-modeling-agentic-llm-inference-performance-on-amd-gpus.html)
> as the canonical source. Code:
> [ROCm/SimOpus](https://github.com/ROCm/SimOpus).
>
> **Authors:** Jifang Xing, Yuchen Shen, Yuan Yue, Bill He, Charles Wu, Andy Luo, Theresa Shan

*Finis coronat opus* — “The end crowns the work.” But what if you could anticipate the outcome before the work is complete? SimOpus (*Sim* for simulation and *opus*, Latin for “work”) helps engineers predict the performance of agentic LLM inference on AMD GPUs before committing to expensive hardware experiments.

## Motivations

Agents are now the engine of inference demand. Inference workloads are expected to account for about 60% of the AI market. The data center AI accelerator market is projected to approach $1.5 trillion by 2030, with data center growth expected to keep accelerating, driven by "increased demand for inference and agentic workloads."[^1] Serving that demand efficiently creates three urgent needs:

- **Optimizing agentic workloads demands accurate, efficient performance modeling.** Agents mix long prompts, short follow-ups, parallel branches and tool waits, so context reuse, batching, request arrivals and the prefill/decode balance never stand still. No deployment stays optimal for long, and the configuration space is far too large to search on hardware. The full InferenceX matrix alone uses about 2 MW of computing power across more than 1,000 chips.[^2] Model performance instead, and LLM engineers can find the best configuration quickly and at very low cost.
- **Data center build-outs require accurate, reliable performance estimates.** Frontier labs are planning multigigawatt deployments, and the platform, GPU count and parallel layout are locked in before a single system exists to test. A wrong call is enormously costly to reverse. Estimates grounded in measurements of the target platform let planners size each build to hit its capacity and performance targets.
- **Recursive self-improvement (RSI) is starving for rich, accurate AMD performance data.** AI agents increasingly optimize AMD-based inference systems and software: ROCm 10's agentic tuning already "profiles workloads, identifies bottlenecks, and applies and validates improvements."[^3] Every such loop is only as sound and as powerful as the data that feeds it.

SimOpus answers all three by reducing the GPU time spent exploring configurations. Wherever compatible performance data exists, teams sweep the configuration space on CPU and spend GPU time only on validating the shortlist. Stop burning GPU hours on configurations you will only throw away. Hardware selection, deployment planning and system optimization all become far cheaper to get right.

- **AI infrastructure and inference-service teams:** find the best deployment as load, concurrency, context reuse and the prefill/decode balance shift, without a GPU sweep for every change.
- **Hardware buyers and solution architects:** size covered platforms and GPU configurations against workload and performance targets before making decisions that carry enormous costs.
- **Inference-framework developers:** draw on measured AMD execution costs to see where time goes, and test scheduling or execution changes on CPU before spending GPU time on the promising ones.

## Design of SimOpus

SimOpus has three main components: **Collector** measures execution times on the target GPU and software stack, **PerfDB** stores those measurements and their hardware and software settings, and **Estimator** combines matching measurements to estimate model performance. Execution costs in the models are expressed as time. Applications, CLI workflows and simulator adapters use the public `simopus.sdk` interface.

![Figure 1. SimOpus architecture. Collector measures the target ROCm implementation; Estimator combines compatible execution times from PerfDB. Arrows show data flow, not elapsed time.](figure-1-simopus.png)

*Figure 1. SimOpus architecture. Collector measures the target ROCm implementation; Estimator combines compatible execution times from PerfDB. Arrows show data flow, not elapsed time.*

### Two ways to study performance

Both methods run performance models on CPU using available measurements, so configuration studies need neither model weights nor target GPUs:

- **Framework Simulator:** study request arrivals, scheduling and cache behavior using an inference engine's native control logic.
- **Built-in Estimator:** compare explicit configurations quickly using simplified system models.

Roofline models describe compute and bandwidth limits. SimOpus uses measured AMD execution costs, and its Framework Simulator reuses the engine's native scheduling and cache logic rather than modeling those policies separately.[^4]

Both methods guide experiments and deployment choices; selected candidates still need hardware validation. New hardware and execution paths require matching measurements or an explicitly supported modeling method. Applications can use SimOpus for parallel scans and searches; SimOpus does not automatically choose or deploy an optimal configuration.

### UMD: one model description for collection and prediction

The Unified Model Description (UMD) describes a model's operations, their tensor shapes and how their execution times combine. It provides the same model description to both paths in Figure 1:

- **Collection:** generate a CollectPlan listing the operations and distinct shapes to measure on the target stack.
- **Prediction:** match the requested work to compatible measurements and combine their execution times into model-level estimates.

Compatible measurements can serve multiple models and configurations. Missing measurements identify what needs further collection. Improving measurement reuse, collection selection and validation remains a research and development direction.

### PerfDB: measurements tied to their hardware and software

PerfDB stores execution times measured at three levels:

- **Operator measurements** cover general matrix multiplication (GEMM), attention and communication for a specific shape, precision, implementation and parallel layout.
- **Module measurements** cover combined framework execution, such as fused attention or mixture-of-experts (MoE) modules.
- **Execution-stage measurements** cover defined parts of model execution, such as prefill, speculative draft generation and verification.

A module or execution stage is measured as a single unit, without counting its internal operations again. Each measurement retains the GPU, framework release, operator libraries, precision, execution mode, shapes and parallel layout needed to select compatible data.

### Framework Simulator: reuse the engine's scheduling logic

The SGLang Simulator integration separates workload generation, engine behavior and execution-time prediction:

- **AgentX Harness**, an AIPerf-derived workload driver in this integration, supplies requests, arrival rules and workflow dependencies.
- **Framework Simulator** schedules requests, looks up cached prefixes, handles chunked prefill, forms batches and advances requests.
- **SimOpus** estimates execution times for the model work prepared by the engine.

The target framework's native scheduler and request-management code determine what runs next. SimOpus returns an estimated execution time for a forward pass or a defined part of that pass. Reusing the engine's control logic keeps simulated behavior close to the target version.

A shared virtual clock combines estimated model execution times and tool delays, so later requests follow simulated completions rather than CPU wall-clock time.

For the tested workloads, CPU simulation achieves a 1.5×–4× speedup over running the same workloads on GPUs, using existing compatible PerfDB measurements.

The integration supports agentic dependencies and context:

- **Multi-turn conversations and shared context:** replay conversation history and let SGLang determine which cached tokens can be reused and which new tokens need processing.
- **Parallel calls and dependencies:** run independent calls concurrently and release later calls when their dependencies finish.
- **Tool and think delays:** use virtual timers while other requests continue.
- **Session concurrency:** count active workflows and preserve conversation and cache state across warmup.

![Figure 2. SGLang Simulator integration. The driver releases requests, the framework prepares model work, and SimOpus returns execution-time estimates. Completion feedback releases dependent calls. The workflow graph connects calls; UMD describes operations within a forward pass. Arrows show data and control flow, not elapsed time.](figure-2-simopus.png)

*Figure 2. SGLang Simulator integration. The driver releases requests, the framework prepares model work, and SimOpus returns execution-time estimates. Completion feedback releases dependent calls. The workflow graph connects calls; UMD describes operations within a forward pass. Arrows show data and control flow, not elapsed time.*

### Built-in Estimator: compare explicit configurations

The Built-in Estimator takes input and output lengths, a fixed batch size and a parallel layout. It combines measured execution times with simplified system models of colocated prefill/decode and separate prefill/decode pools. Sweeping these inputs shows latency/throughput trade-offs; component breakdowns show which parts of the model dominate execution time.

These simplified models do not reproduce an engine's complete scheduler or produce a request-latency distribution. See comparison scope and accuracy in the original article.

## Experiments and Examples

All plots show interactivity (tok/s/user) horizontally and Total Token Throughput per Chip (tok/s/chip) vertically; one chip is one allocated GPU. The two Framework Simulator plots use P90 interactivity: 1 divided by the 90th percentile of per-token latency in seconds. Kimi-K3 uses mean interactivity: 1 divided by mean time per output token (TPOT) in seconds.

Throughput counts input plus output tokens over each source's benchmark interval, including cached input where present. Cached tokens count toward the served workload even when their computation is reused. Filled markers trace the best tested trade-offs; hollow markers show the other sampled settings. Selected labels identify concurrency (C); in Figure 5, B is the estimator's batch size and C is serving concurrency.

The agentic and long-context studies use SGLang Simulator with DeepSeek-V4.1-Flash (V4.1 Flash) on AMD Instinct MI355X.

### Agentic study: completion-dependent arrivals

In an agentic workload, completing one call can start dependent calls or resume its parent workflow. The V4.1 Flash AgentX comparison contains nine matched 3,600-second configurations: tensor parallelism of two (TP2) at session concurrency 1, 4, 8, 16, and 32; TP4 at 1, 2, 8, and 16. Session concurrency counts active workflows, not batch size. The experiment replays recorded workflows; it does not run real tools or generate new agent plans.

The curves compare the SGLang 0.5.21 simulation, the AMD internal measurements, and the October 15 InferenceX results[^5] for the same nine replay configurations. P90 interactivity uses per-token latency over the full response interval.

![Figure 3. Closed-loop AgentX curves at P90 interactivity, with TP2 and TP4 pooled into one Pareto curve per source. Across the nine SGLang 0.5.21 configuration pairs, simulation differs from the AMD internal measurements by 3.45% mean absolute percentage error (MAPE) for P90 interactivity and 2.21% for per-chip throughput. Circles mark TP2 and squares mark TP4. Throughput counts input plus output tokens, including cached input, over the observed benchmark duration and is normalized by GPU count.](figure-3-simopus.png)

*Figure 3. Closed-loop AgentX curves at P90 interactivity, with TP2 and TP4 pooled into one Pareto curve per source. Across the nine SGLang 0.5.21 configuration pairs, simulation differs from the AMD internal measurements by 3.45% MAPE for P90 interactivity and 2.21% for per-chip throughput. Circles mark TP2 and squares mark TP4.*

### Long-context study: prefix reuse

The long-context study compares simulation with hardware on the same GPU and SGLang 0.5.22 for 128K and 256K prefix-reuse workloads. Each request adds 512 new tokens and generates 2K output tokens, with nine TP2/TP4 configurations per context.

Figure 4 plots P90 interactivity against per-chip throughput, measuring per-token latency after the first output token. Both sources are given the same average number of accepted tokens per speculative decoding step.

![Figure 4. Prefix-reuse curves at P90 interactivity for simulation and hardware, with nine configuration pairs per context. For 128K, MAPE is 5.64% for P90 interactivity and 12.36% for per-chip throughput. For 256K, MAPE is 6.02% for P90 interactivity and 13.74% for per-chip throughput. The simulated cached prefix is 512 tokens longer, so these values describe the plotted comparison rather than a same-input accuracy test.](figure-4-simopus.png)

*Figure 4. Prefix-reuse curves at P90 interactivity for simulation and hardware, with nine configuration pairs per context. For 128K, MAPE is 5.64% / 12.36%; for 256K, MAPE is 6.02% / 13.74% (interactivity / per-chip throughput).*

### Built-in Estimator: Kimi-K3

The Kimi-K3 study compares the Built-in Estimator's fixed-batch estimates with an SGLang serving sweep at matching concurrency settings. Actual serving batches can vary during a run. The study uses eight MI355X GPUs, SGLang 0.5.22, TP8, BF16 attention and an FP8 KV cache. It covers 35 matched workload settings: five input/output-length pairs and seven batch sizes, from 1 to 64.

Over the complete 35-setting study, MAPE is 4.19% for interactivity and 4.00% for throughput, using aligned token counts. MAPE weights matched settings equally. The statistics include the 8,192-input/1,024-output workload, which is omitted from Figure 5.

![Figure 5. Kimi-K3 trade-offs at mean interactivity for four selected length pairs (28 settings). The Built-in Estimator reports mean performance with no request-latency distribution, so this study has no P90 to plot.](figure-5-simopus.png)

*Figure 5. Kimi-K3 trade-offs at mean interactivity for four selected length pairs (28 settings). The Built-in Estimator reports mean performance with no request-latency distribution, so this study has no P90 to plot.*

## What's next

Building on the roadmap, our next priorities are:

- **More models, frameworks and complex agentic workloads:** extend coverage of frontier models and techniques such as quantization, pipeline parallelism (PP) and decode context parallelism (DCP). Add Framework Simulator integrations for vLLM, ATOM and other inference frameworks. Address the performance demands of multi-turn conversations, tool calls, parallel branches, context reuse and rapidly changing load.
- **RSI and optimization agent interfaces:** extend the public SDK so agents can query performance data, scan workloads and configurations, inspect cost breakdowns and compare candidates. Use simulation to guide hardware experiments in recursive self-improvement (RSI) loops.
- **Distributed inference at scale:** model scale-up and scale-out systems, including GPU supernodes and multi-node clusters. Capture compute, memory, communication, placement, contention and execution overlap across these topologies.
- **SOTA guide for new AMD platforms:** use compute, memory and interconnect specifications to project the performance of state-of-the-art (SOTA) inference on platforms such as AMD Instinct MI450 and MI455. Compare model, precision and parallelism choices to guide early platform and deployment planning, then validate projections as target-platform measurements become available.
- **Guidance for system optimization:** improve execution and scheduling models for existing hardware and operator implementations. Study bottlenecks, communication and execution overlap to guide engine optimizations, distinguishing practical optimization targets from performance bounds under idealized assumptions.

## Get started

Explore the [SimOpus repository](https://github.com/ROCm/SimOpus). Start with one of two CPU workflows:

- **Run a first serving simulation:** set up the SGLang Simulator, then run the first serving simulation to get request timings and serving throughput.
- **Run a first CPU estimation:** set up the Built-in Estimator, then get latency and throughput estimates with the Kimi-K3 example.

After setup, run the Kimi-K3 example inside the container. Select matching completed runs in the recipe as the example explains, and replace the path below with your PerfDB directory (`/perfdb` with the setup guide's mount):

```bash
simopus estimator --run \
  --recipe docs/examples/estimator/first-prediction/recipe.yaml \
  --perfdb-dir "<PerfDB directory>" \
  --output results/first-estimation
```

Read the printed `summary.csv`, then follow a result to its component costs. To change request arrivals, concurrency or agentic inputs, follow the native workload example.

The first examples run on CPU in Linux containers with compatible PerfDB measurements supplied separately; GPU counts describe the simulated deployment. The SGLang Simulator and Built-in Estimator support pages describe maintained workloads and their limits.

Use measured execution costs to compare candidates on CPU, inspect why they differ, and focus hardware experiments on the choices that matter.

## Authors

- Jifang Xing
- Yuchen Shen
- Yuan Yue
- Bill He
- Charles Wu
- Andy Luo
- Theresa Shan

## Source

Originally published on AMD Developer Central:
[SimOpus: Modeling Agentic LLM Inference Performance on AMD GPUs](https://www.amd.com/en/developer/resources/technical-articles/2026/simopus-modeling-agentic-llm-inference-performance-on-amd-gpus.html)
(Dec 15, 2026). © 2026 Advanced Micro Devices, Inc. Forwarded here for personal archival and easier reference.

[^1]: AMD Chair and CEO Dr. Lisa Su, remarks at the 2026 OCP Global Summit, as reported by TrendForce on October 13, 2026, and AMD Third Quarter 2026 Financial Results: Prepared Remarks, November 3, 2026, p. 1.

[^2]: SemiAnalysis, “AgentX - InferenceXv3: Does the CUDA Moat Hold Up in Agentic Inferencing?” August 24, 2026.

[^3]: AMD Third Quarter 2026 Financial Results: Prepared Remarks, November 3, 2026, p. 4, on agentic performance tuning with ROCm.AI.

[^4]: Samuel Williams, Andrew Waterman and David Patterson, *Roofline: An Insightful Visual Performance Model for Floating-Point Programs and Multicore Architectures*, eScholarship item 5tz795vq. See the Simulator architecture for SimOpus's native-control integration.

[^5]: SemiAnalysis InferenceX, October 15, 2026 AgentX replay measurements for DeepSeek-V4.1-Flash on MI355X, GitHub Actions run 38550677673. See the data and configuration selection for Figure 3.
