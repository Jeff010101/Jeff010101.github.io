---
title: SimOpus
summary: Explainable LLM inference performance modeling and simulation on AMD GPUs, with a focus on agentic workloads.
date: 2026-12-15
authors:
  - me
categories:
  - AI System
tags:
  - LLM Inference
  - Agentic AI
  - Performance Modeling
  - AMD
  - Simulation
draft: false
image:
  focal_point: Center
  alt_text: SimOpus models agentic LLM inference performance on AMD GPUs.
links:
  - type: site
    url: https://github.com/ROCm/SimOpus
  - type: site
    url: https://www.amd.com/en/developer/resources/technical-articles/2026/simopus-modeling-agentic-llm-inference-performance-on-amd-gpus.html
  - type: site
    url: /blog/simopus-modeling-agentic-llm-inference/
---

SimOpus is a performance modeling, prediction, and simulation platform for large language model systems, with a focus on **agentic and other complex workloads**. It combines measurements from AMD GPUs with modeling and simulation so teams can explore models, workload dynamics, inference engines, deployment configurations, and hardware without always needing direct access to the target GPUs.

<!--more-->

## Highlights

- **Built-in Estimator:** compare latency and throughput across batch sizes, input/output lengths, and parallel layouts on CPU.
- **Framework Simulator:** study request arrivals, concurrency, scheduling, prefix reuse, and dependent agent calls using an engine's native control logic (SGLang Simulator).
- **PerfDB + UMD:** measure execution costs on AMD GPUs, store them with hardware/software context, and reuse them for multi-model prediction.

## Links

- Code: [ROCm/SimOpus](https://github.com/ROCm/SimOpus)
- AMD article: [SimOpus: Modeling Agentic LLM Inference Performance on AMD GPUs](https://www.amd.com/en/developer/resources/technical-articles/2026/simopus-modeling-agentic-llm-inference-performance-on-amd-gpus.html)
- Blog forward: [personal archive](/blog/simopus-modeling-agentic-llm-inference/)

## Authors

Jifang Xing, Yuchen Shen, Yuan Yue, Bill He, Charles Wu, Andy Luo, Theresa Shan
