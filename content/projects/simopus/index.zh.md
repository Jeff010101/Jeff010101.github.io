---
title: SimOpus
summary: 面向 AMD GPU 的可解释 LLM 推理性能建模与仿真，重点覆盖智能体等工作负载。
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
isCJKLanguage: true
image:
  focal_point: Center
  alt_text: SimOpus 在 AMD GPU 上建模智能体 LLM 推理性能。
links:
  - type: site
    url: https://github.com/ROCm/SimOpus
  - type: site
    url: https://www.amd.com/en/developer/resources/technical-articles/2026/simopus-modeling-agentic-llm-inference-performance-on-amd-gpus.html
  - type: site
    url: /zh/blog/simopus-modeling-agentic-llm-inference/
---

SimOpus 是面向大语言模型系统的性能建模、预测与仿真平台，重点覆盖 **智能体及其他复杂工作负载**。它将 AMD GPU 上的实测执行代价与建模/仿真结合，帮助团队在不总是直接占用目标 GPU 的情况下，探索模型、工作负载动态、推理引擎、部署配置与硬件选择。

<!--more-->

## 要点

- **Built-in Estimator：** 在 CPU 上比较不同 batch、输入/输出长度与并行布局下的延迟与吞吐。
- **Framework Simulator：** 复用推理引擎原生调度与缓存逻辑（如 SGLang Simulator），研究到达过程、并发、前缀复用与依赖调用。
- **PerfDB + UMD：** 在 AMD GPU 上采集执行代价，按软硬件上下文入库，并复用于多模型预测。

## 链接

- 代码：[ROCm/SimOpus](https://github.com/ROCm/SimOpus)
- AMD 原文：[SimOpus: Modeling Agentic LLM Inference Performance on AMD GPUs](https://www.amd.com/en/developer/resources/technical-articles/2026/simopus-modeling-agentic-llm-inference-performance-on-amd-gpus.html)
- 博客转发：[个人站点存档](/zh/blog/simopus-modeling-agentic-llm-inference/)

## 作者

Jifang Xing、Yuchen Shen、Yuan Yue、Bill He、Charles Wu、Andy Luo、Theresa Shan
