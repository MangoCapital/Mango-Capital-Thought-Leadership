---
title: "The GPU Infrastructure Software Opportunity"
---

# The GPU Infrastructure Software Opportunity

## [*Robin Vasan*](https://www.linkedin.com/in/robinvasan/)

*Founder / Solo GP at Mango Capital \| Seed Stage Venture Capital*  
*December 4, 2026*

When I started Infinity Financial Technology in 1989, the enterprise software market was still in its infancy. Corporations were transitioning from vertically integrated mainframe solutions to Unix systems. The move off the mainframe meant that operating systems, databases, middleware and monitoring tools all had to be rebuilt for the new platform. Nobody had a choice. Enterprises were adopting new hardware and software platforms.

We are in the middle of the next one of these shifts. The world is moving from CPU-centric computing to AI-centric computing, and GPUs are forcing every layer of the compute and data stack to be reimagined. We are still in the very early innings.

### **We've Seen This Movie Before**

Hardware architectures don't change very often. But when they do, a new market for infrastructure software opens up. In the '80s and early '90s, the shift from mainframe to RISC-based client-server created one. Then came x86 dominance, the web, and later cloud-native. Each transition followed the same arc: a new silicon substrate arrives, the old tooling can't keep up, and a generation of infrastructure software companies gets built to fill the gap.

So why now? Three things have converged. AI training and inference have made compute demand effectively unbounded. GPU capacity has become the most expensive line item in the technology budget. And NVIDIA is no longer the only choice. That competition takes three distinct forms, each aimed at a different kind of workload:

* Like-for-like alternatives. AMD's Instinct MI350 and MI400 series are general-purpose GPUs sold to the same customers for the same mix of training and inference, though AMD still holds only a mid-single-digit share of a market NVIDIA dominates.  
* Hyperscaler silicon. Google's seventh-generation Ironwood TPU and Amazon's Trainium3 span training and inference, while Microsoft's Maia 200 is purpose-built for inference. None of them compete for open-market share. They exist to lower the cost per token inside Google Cloud, AWS and Azure.  
* Inference specialists. Cerebras's wafer-scale engine and Groq's LPU skip general-purpose training almost entirely and optimize for one thing: deterministic, low-latency inference.

More silicon means more heterogeneity, and more heterogeneity means more software. The hardware is ahead of the software. And that gap is where the opportunity lives.

### **The Dirty Secret About GPU Utilization**

Let's acknowledge the uncomfortable reality underneath the hype. Most GPU clusters today are economically misconfigured. The industry has quietly accepted 25–40% utilization as normal. On a 1,000-GPU cluster of NVIDIA GB200 NVL72 instances at current CoreWeave rates, that means somewhere between \$4.6M and \$5.8M per month in capacity that organizations are paying for and not using. (It happens more often than anyone admits.)

Why? Because the tooling hasn't kept pace with the hardware. GPU workloads are a fundamentally different beast from CPU workloads. They span Python runtimes, CUDA kernels, inference engines written in Rust and C++, multi-node communication fabrics, and memory hierarchies that need careful orchestration across devices. The monitoring agents, profilers and observability platforms we built for CPU clusters weren't designed for any of it.

And the default response has been to buy more hardware. A new cluster running at 30% utilization doesn't solve the problem. It compounds it. Over a two- or three-year infrastructure cycle, that becomes a cost base that is structurally higher than it ever needed to be.

### **What the GPU Stack Actually Needs**

So what does the right software look like? At minimum, four capabilities that barely exist today as production-grade software.

A runtime built for GPU isolation and density. Today's GPU instances run on general-purpose guest operating systems designed for a different era. When every inference endpoint and every AI agent wants its own isolated slice of expensive hardware, the layer underneath has to be rebuilt for it.

Security and telemetry that go below the driver boundary. Conventional endpoint, cloud workload and runtime security tools stop at the CPU. The GPU has its own firmware, its own memory and its own path onto the PCIe bus, and the tools we use to watch it were never built to see inside it. NVML, NVIDIA's management library, is the standard most monitoring software is built on. It works, but critical calls like clock-domain queries and process utilization sampling carry overhead that compounds in tight production loops. At scale that becomes real cost, and there's no path to fixing it if you don't own the stack.

Always-on observability. Production regressions in GPU workloads are frequently intermittent and load-dependent. A problem that appears after hours of sustained inference under a particular input distribution will never show up in a five-minute profiling window. You need evidence that exists when the regression occurs, not evidence you try to reconstruct afterward.

Workload analysis that crosses language boundaries and spans the fleet. Most AI workloads are written in Python on PyTorch, but modern inference runtimes like SGLang move execution into Rust or C++. When the profiler can't cross that boundary, it loses the thread. A Python GIL contention issue that's starving your GPU looks, from the outside, like low utilization with no obvious cause. And most profilers work per process and per node, while the bottlenecks that cost the most in large clusters (NCCL synchronization lags, memory fragmentation, multi-node contention) start on one node and show up across the whole fleet. You need a single coherent view, from the Python call to the GPU instruction, across every machine.

### **Where We Have Already Invested**

At Mango Capital, we backed three companies at inception, each attacking a different layer of this problem. Let me walk through them from the bottom of the stack up.

**Unikraft: the runtime.** [Felipe Huici](https://www.linkedin.com/in/felipe-huici/) and the [Unikraft](https://www.linkedin.com/company/unikraft-sdk/) team have spent years rethinking the operating system for the cloud, with lightweight microVMs that boot in milliseconds, pack far more densely, can be snapshotted / resumed and instantly scale to zero. Quite a few Mango Capital portfolio companies leverage Unikraft to provide an extremely responsive and cost-efficient infrastructure for services like edge functions (Netlify), database (Prisma) and browsers (TinyFish).

The team has now translated the same scale to zero and time-sharing semantics from the CPU over to the GPU. With Unikraft, the GPU is no longer a fixed resource that a single VM can use at a time, and so sits mostly idle at great cost. If a microVM is idle, then the platform will transparently hand the GPU over to another microVM, dramatically increasing utilization. With these semantics, they are transforming the GPU into a first-class citizen of the runtime layer, not a bolt on.

**Stealthium:** the security control plane. If you run a large GPU cluster, you are probably running a \$50M+ asset that your security stack can barely see. [Ahmed Shosha](https://www.linkedin.com/in/ahmedfshosha/) and the [Stealthium](https://www.linkedin.com/company/stealthiumio/) team are building the security control plane for the GPU and accelerator layer. Rather than inferring GPU activity from the host, Stealthium instruments the GPU, the driver and the workload directly, and works alongside the controls you already have.

The proof is in the research. When a University of Toronto team disclosed GPUBreach, a Rowhammer-based attack that escalates privileges through NVIDIA's driver, Stealthium published a detection method within days. And last month, Stealthium's own researchers disclosed NvRoot and ForgePtr: two NVIDIA Linux driver flaws, present since 2022, that let an unprivileged user on a shared GPU server take over the host. As the team put it, "MIG partitions the GPU. It does not partition the driver." For any neocloud selling slices of a GPU, that is the whole ballgame.

The foundation matters too. Stealthium's driver-level telemetry is roughly 900x faster on clock-domain queries and 386x faster on process utilization sampling than the NVML path, with a memory footprint of 2.3–2.7 MB versus 22+ MB. Observability that cheap can run everywhere, and that's what makes enforcement possible. Their customers are the operators with the most to lose: neoclouds, AI labs, and companies building their own accelerator infrastructure.

**Zymtrace: the optimization layer.** [Israel Ogbole](https://www.linkedin.com/in/israelo/) and [Joel Höner](https://www.linkedin.com/in/athre0z/) started [zymtrace](https://www.linkedin.com/company/zymtraceai/) with a simple belief: a profiler should do more than hand you a flamegraph. Zymtrace follows a call from Python through native code and across CUDA kernel launches into GPU instruction execution, with full context preserved. Then it routes that context to an AI agent that raises the fix as a pull request.

In a public case study with Anam, Zymtrace found Python GIL contention that was starving the GPU between kernel launches: a cross-layer, intermittent problem that was invisible to PyTorch Profiler and Nsight. The result was 2.5x lower latency and 90% higher throughput on the same hardware, with no model changes. Across larger enterprise deployments, they're seeing throughput gains of up to 7.5x.

**The Opportunity Is Bigger Than It Looks**

GPU compute is now the hardware substrate for AI. Every company building AI-powered products at scale is, whether it realizes it or not, becoming a GPU infrastructure operator. Most have no idea how much they're leaving on the table, in dollars or in risk.

The companies that build the runtime, security, observability and optimization layers for these new AI workloads will occupy the positions held previously by vendors like VMware, Symantec, New Relic and others. The market is large, the problem is real, and the current tooling is nowhere near sufficient.

And that's the big deal about the GPU software stack. The hardware shipped first. The software is being built now, and as with every platform transition before it, the winners will be the ones who go deepest, earliest.

Mango Capital is excited to have supported Unikraft, Stealthium and Zymtrace since inception and we remain active in exploring additional GPU infrastructure software market opportunities. If you are building in this layer, or operating GPU infrastructure and feeling these problems firsthand, we would love to hear from you.

*Disclosure: Mango Capital is an investor in Unikraft, Stealthium and Zymtrace.*
