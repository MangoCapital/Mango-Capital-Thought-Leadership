---
title: "Linux Syscalls and Agent Primitives"
---

# Linux syscalls and Agent primitives

Agent infrastructure won’t be one platform. It will be many small primitives that compose. And Linux provides a lens into how agent primitives will be defined \-- and how huge enterprise infrastructure markets will be redefined.  

My thinking has been influenced by early object-oriented design combined with open source and serverless approaches to enterprise software architectures. Most applications are built by decomposing software into granular components combined into workflows. The [Tao of Hashicorp](https://www.hashicorp.com/en/tao-of-hashicorp) provides foundational concepts. Start from the workflow, not the technology. Build small, narrowly scoped components that combine. Treat each service as an independent process that talks to other services as communicating sequential processes. 

Apply that to agents and the question changes. It’s no longer which agent platform wins? It’s which are the core primitives and how do the primitives combine and where do strategic layers form.

## Unix and Linux are the map

We’ve seen this before. Every program on a Linux machine is ultimately built from a small, stable vocabulary of system calls. There are roughly 350 in total, but about 100 of them (openat, mmap, clone, futex and friends) cover most of what matters: processes, memory, files, networking, signals, time and security.

Almost nobody calls them directly. malloc is a friendly wrapper over mmap and brk. A web server is, at its core, socket, bind, listen and accept4 in a loop. And the shell pipe, which arrived in Unix in 1973, lets small programs that know nothing about each other do useful work together. A few load-bearing calls, many compositions.

The contract matters as much as the calls. Linux has a famous rule: don’t break userspace. The kernel team can rewrite the internals of read as often as it likes, because the promise to the caller stays put. That stability is what gave everyone above the kernel the confidence to build.

## Why now?

For years, software waited for a person to click the button. Agents click it themselves. Models can now plan a multi-step task, call tools and recover from some of their own mistakes. Open protocols such as MCP, give agents a common way to discover and call those tools.

But, an agent that acts needs far more from its infrastructure than a chatbot that answers. It needs somewhere safe to run. It needs an identity, credentials it can use without leaking, memory that outlives a session, a budget, and a record of what it did. Most of our existing infrastructure assumes that a human is at the keyboard or that a developer wrote every step in advance. With agents, neither is true.

## Three layers, one pattern

The agent stack can be mapped into three broad layers:

1. **Kernel:** About 100 syscalls. Processes, memory, I/O, isolation.

2. **Platform:** Services for running many agents for many tenants. Runtime, IAM, registry, telemetry, policy, model serving, metering.

3. **Agent actions:** Things an agent actually calls. Search, Fetch, Browse, Session, Vault, Remember, Pay.

The same logic runs through all three. A handful of primitives in each layer carry the load, and most of the rest are named combinations of them.

### Layer 1: The kernel

The kernel answers the most basic questions. What is running? What memory does it have? What can it read, write and talk to? What is it forbidden to do?

For agents, that last question is the interesting one. An agent may run code that a model wrote a few seconds ago and no human has reviewed. The kernel already has the tools to contain it. clone can start a process in its own namespaces, with its own view of the system. seccomp restricts which system calls that process may make. landlock\_restrict\_self lets a process limit its own file access without needing root.

None of this was built for agents. That’s the lesson of containers, too. The key isolation features were in Linux for years before Docker arrived and wrapped them in a workflow that developers wanted to use. The primitives were there. The right interface was missing.

Even this kernel layer has unique opportunities for startups. Distributing kernel functions across clusters can produce significant performance and cost efficiencies. And emerging compute, network and storage hardware will be required for exabyte-scale processing. 

### Layer 2: The core agent services

Agents want primitives that correspond to their units of work. This is a breakdown of the five key jobs: 

* **Run the work.** Runtime, Container, Scheduler and Autoscale decide where an agent executes and how quickly it starts. Agent workloads are bursty, and they spend much of their time waiting on a model or a website, so cold starts and idle cost matter a great deal.

* **Know who is acting.** Tenant, IAM, ServiceAccount and Federation establish identity. An agent isn’t quite a user and isn’t quite a service. It often acts for a person, with some of that person’s authority, for a limited time.

* **Set the rules and keep the evidence.** PolicyEngine, KMS, Telemetry and Ledger decide what is allowed, protect the keys and record what happened. A stack trace tells you what the code did. With an agent, you also want to know why it chose that step.

* **Serve the intelligence.** Serve, Router, Guardrail, Eval and ToolRegistry manage models, and the tools they may call, as versioned, tested and replaceable parts.

* **Account for it.** Meter, Billing, Wallet and Escrow track usage and settle up. When one request can fan out into hundreds of model and tool calls, metering becomes part of the architecture.

There is also a newer group for agents working with other agents: AgentRegistry, Broker, Reputation, Arbitration. How does my agent find yours, decide to trust it, and resolve a dispute over whether the job was done? We are still early here, and these are the least settled primitives on my map.

Much of this layer will look familiar. Kubernetes, Open Policy Agent and OpenTelemetry already do versions of these jobs. The opportunity is where an agent breaks an old assumption, as it does with the scale and lifetime for compute and identity, and the existing services can’t simply be stretched to fit.

### Layer 3: Agent actions

This is the layer an agent sees: the verbs it uses to get something done. They fall into a few families:

* **Find and read:** Search, Fetch, Browse, Extract. Fetch downloads a known page. Browse renders it in a real browser. Extract turns it into structured data.

* **Act:** Click, Type, Submit, Book, Order, Pay. These change something in the world, and some of them can’t be undone.

* **Be someone:** Session, Login, Vault, Delegate. These let an agent carry an identity from one step to the next, ideally without the model ever seeing a password.

* **Remember:** Store, Remember, Recall, Forget. Forget gets the least attention, and stale memory can be worse than no memory at all.

* **Stay in bounds:** Permit, Consent, Gate, Audit, Rollback. These determine whether a company will let an agent near anything important.

* **Coordinate:** Schedule, Watch, Spawn, Pipeline, Checkpoint. These turn a single action into work that runs for hours or days.

A few of these carry most of the weight. Vault sits under nearly everything involving identity and money. Store sits under nearly everything involving data. There are enormous market opportunities at the context store layer. There are many different shapes of how the data should be represented (json,  sql, graph, cube, vector, log and more). And these new context stores should include aspects of ETL pipelines to ingest and index a broad collection of data sources. 

For anything involving the web there are several key agent primitives around Search, Fetch and Browse which underlie almost everything an agent will do on the web. The scale required of these will quickly surpass billions of calls per hour. Get one of those wrong and everything above it inherits the problem.

## Where the layers meet

The layers connect in predictable places. Pick an agent action and you can usually trace it down. A Sandbox runs on an optimized distributed runtime, which rests on kernel calls such as clone and seccomp. A Vault is usually backed by a platform key management service. Remember is an agent’s view onto a multi-faceted context store or a data lake, and Audit writes to a platform ledger. Pay sits on wallets and escrow.

Now put them to work. Suppose you ask an agent to reorder a part from a supplier when stock runs low. Watch notices the drop. Recall brings back the supplier you used last time. Login pulls a credential from Vault and opens a Session. Search, Browse and Extract find the part and its price. Permit checks the amount against your limit, and Gate holds the order for your approval if it’s over. Pay completes it, and Audit writes it all down.

That’s eleven primitives for one mundane errand. No single step is exotic. The value is in how cleanly they hand off to each other, and what happens when one of them fails. If the site times out just after Pay, does the agent try again? A good primitive has an answer to that in its contract.

Many primitives that look new are thin, agent-facing wrappers over services we already know. That’s a feature. The hard part is choosing the right boundaries and contracts.

## The layers get adopted in order

There is an order of adoption to these layers, and it follows the way an operating system boots. Compute and connectivity come first. State and identity follow, then agent-facing actions such as login, browse and search, then orchestration. Metering, billing and marketplaces come last, once there is something worth metering.

Those first layers are some of the most important. Every agent needs a safe place to run and a reliable way to reach the outside world before it can do anything useful. They are chosen early, everything else is built on top of them, and that makes them hard to replace.

Position in the stack also creates leverage. Some layers could become key points of distribution with strong partnership potential. A runtime or a gateway that every agent passes through is a natural place to offer identity, memory or payments from someone else. Other primitives could open up into much larger markets. A company that starts by checking an agent’s permissions can grow into audit and compliance, and one that starts with metering can grow into billing and, eventually, a marketplace.

The most durable companies will own a primitive that others compose with. A clear job, a clean API, and no demand that you adopt the whole stack. Identity, permissions, memory, payments and audit are all contracts waiting to be defined well.

While the above discussion was focused on agent infrastructure with Linux as a reference guide for core services. These same principles apply to AI native applications across verticals. Decompose the business processes into workflows and build vertical specific agent primitives. Ingest and index the industry specific data across as wide an array of internal and external systems. Then build targeted industry models and agent primitives that can provide insights and automate workflows. Start with a unique focus and expand from there.

At Mango Capital, this is how we look at agent infrastructure and intelligent vertical applications. So, if you’re building core agent or industry specific primitives, we would like to hear from you. Which agent primitives do you think are the most strategic and valuable?

