---
layout: post
title: "LLM Inference Fundamentals: How GPU Memory Shapes Performance"
description: "Understand host DRAM, GPU VRAM, on-chip storage, prefill, decode and KV cache—and why memory movement shapes LLM inference."
date: 2026-12-25 15:00:00 +0000
tags: [llm, inference, gpu, memory, kv-cache, local-ai, ai-platform]
---

LLM inference starts with a practical constraint: **the GPU can only compute as fast as the required data can reach its compute units**.

Model quality matters, but so do memory capacity, bandwidth and data placement. To understand token generation, start with the memory hierarchy.

## GPU memory architecture: three different jobs

For a typical discrete-GPU deployment, think of three tiers: host CPU DRAM, GPU device memory, and on-chip working storage. This is a simplified model: actual GPUs also have multiple cache levels, and unified-memory systems have a different physical layout.

![Original diagram of host DRAM, GPU device memory, on-chip working storage and GPU compute]({{ '/assets/images/posts/llm-inference-memory-hierarchy.svg' | relative_url }})

### Host DRAM: large capacity, a slower path to the GPU

Host memory is often the largest pool available. Model checkpoints commonly move from storage into CPU memory before being placed on the GPU.

The important distinction is not simply that DRAM is slow: **moving data between host memory and a discrete GPU crosses an interconnect**, commonly PCIe. That path usually provides less bandwidth than the GPU's local device memory.

When a model fits in GPU memory, loading its weights is typically a startup task. Those weights remain resident and serve many requests. But “loaded once” is not universal: model swapping, layer streaming and CPU offloading can introduce repeated transfers during inference.

### VRAM: the main inference working set

GPU device memory—commonly called VRAM—holds the resident model weights, retained KV cache, activations and runtime buffers. Accelerators may use HBM; other GPUs use GDDR. VRAM and HBM are therefore not interchangeable terms.

This pool is much larger than on-chip storage and offers high bandwidth to the GPU. Its capacity determines whether the model **and its workload** fit. Weights alone are not the complete memory requirement.

Host DRAM is often larger than one GPU's VRAM, but this is a deployment-dependent relationship, not a hardware law.

### On-chip storage: small, fast and temporary

Registers, shared memory and caches provide fast storage close to the GPU's compute units. Kernels use these resources for small weight tiles, chunks of attention data, intermediate values and partial accumulations.

The entire model and full KV cache do not normally live here. Instead, the GPU repeatedly brings active portions of data closer to computation.

These temporary buffers are reused when their work completes; cache lines may be retained or evicted by hardware. **It is not that every chunk is discarded after the GPU makes a decision.** Important results are preserved where needed, while the persistent weights and retained KV state remain available for later steps.

## How transformer layers use this hierarchy

Each transformer layer transforms a hidden state through attention and feed-forward operations, alongside normalization and residual connections.

Conceptually, execution follows this pattern:

1. Read the current hidden state and required weights from device memory.
2. Bring active tiles into registers, shared memory or caches.
3. Compute attention and feed-forward operations.
4. Preserve outputs for the next operation or layer.
5. Reuse temporary storage for the next tile.

Efficient kernels may fuse operations and avoid writing every intermediate tensor back to VRAM. The general principle remains: **keep reusable state resident and minimize unnecessary memory traffic**.

### NVIDIA example: memory speed across the hierarchy

For example, an NVIDIA A100-style hierarchy gives a practical feel for the gap between these layers:

- **Host machine main memory / CPU DRAM:** about **12 GB/s** transfer path toward the GPU
- **GPU VRAM / HBM:** about **40 GB** capacity and roughly **1.5 TB/s** bandwidth
- **GPU SRAM:** about **20 MB** capacity and roughly **19 TB/s** bandwidth

The exact numbers vary by GPU generation and memory technology, but the pattern stays the same: host memory is the slow staging layer, VRAM/HBM is the main device workspace, and SRAM is the tiny high-bandwidth layer directly feeding the compute units.

## Prefill and decode are different workloads

**Prefill** processes the prompt, largely in parallel across its token positions under causal attention, and builds the initial KV cache. Larger matrix operations can make this phase compute-intensive.

**Decode** generates subsequent tokens autoregressively. Each step processes the newest position through the model's layers while reusing cached history. It is not a complete recomputation of every previous position.

At small batch sizes, decode is often memory-bandwidth-bound: the GPU spends substantial time reading weights and attention history. Larger batches can reuse weight reads across requests, although they also increase memory demand and can change latency.

The one-token-per-step description is the basic model; speculative decoding can propose and verify multiple tokens together.

## What the KV cache actually stores

Attention produces queries, keys and values. The KV cache retains **keys and values**, normally per attention layer, for the context being kept. Queries are generally temporary.

During decode, the current query attends to permitted cached keys and values, including the current position. New K/V entries are added as the position is processed—not after final token selection as a separate global step.

The cache avoids recomputing the prefix's K/V representations. It does **not** eliminate the work of reading attention history.

For standard full-context attention, cache demand grows with retained tokens and active sequences. Sliding-window attention, prefix sharing, cache quantization and paging can change the practical footprint.

## Why a model that fits can still run out of memory

A useful capacity model is:

**Device memory required = weights + KV cache + activations + runtime/workspace overhead.**

Weight precision changes the fixed footprint. Context length and concurrency change the cache footprint. Quantizing weights does not automatically quantize the KV cache.

For conventional attention, a simplified cache-sizing formula is:

```
KV bytes = 2 × layers × retained tokens × KV heads
           × head dimension × bytes per element × active sequences
```

The factor of two accounts for keys and values. Actual allocation also depends on the serving engine, fragmentation and parallelism strategy.

This is why choosing hardware based only on a model's parameter count is insufficient. A short single-user prompt and a long-context multi-user service are different capacity problems.

## What this means for an inference platform

Monitor both capacity and behavior:

- GPU memory usage and KV-cache occupancy
- Time to first token and inter-token latency
- Throughput, batch size and queue depth
- Offloading, evictions and out-of-memory failures

Load-test realistic context lengths and concurrency, not just a single short prompt. Define limits for retained context and active requests before saturation occurs.

Plan recovery as well: admission control, bounded queues and smaller approved models can help during capacity pressure. Cloud fallback should only be used when data policy allows it; otherwise fail clearly rather than silently moving sensitive data elsewhere.

## Final thought

LLM inference is not simply “load a model and generate tokens.” It is a pipeline of data movement and computation.

**Host DRAM provides staging and optional offload capacity. VRAM holds the main working set. On-chip storage holds the active slices needed for immediate computation.**

Understanding those roles helps explain why model size, context length and concurrency affect both performance and hardware requirements—and why memory architecture belongs at the center of an AI platform design.
