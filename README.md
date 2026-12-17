# Agentic OS Labs

**An operating system for agents that can be trusted with real work.**

Agents can already write code, browse the web and run commands. What they lack is the infrastructure to be trusted with consequential work: authority scoped to a task, budgets that bind at the moment of action, continuity across waits, and a durable record of what changed in the world.

Agentic OS Labs is building that layer.

## The gap

Today’s operating systems were designed for applications people drive directly. Agents are a different workload: they wait, retry, delegate, spend and act on our behalf. Bolted onto an app model, the important questions stay unanswered.

- **Permissions stop at the app.** Install-time scopes describe an app, not a task. Authority should be bound to intent, scope and time — and weaken whenever it is delegated.
- **Costs are metered, not bounded.** An agent loop can multiply its spend before anyone notices. Budgets belong to the task and must be enforced when an action is taken.
- **Actions are logged, not recorded.** Traces show calls. They do not say what changed, who authorised it, or how to undo it.

The missing layer is not a better model. It is trust infrastructure.

## The model

Agentic OS puts the task at the centre and makes authority, cost and consequences first-class parts of the runtime.

| Primitive | What it means |
| --- | --- |
| **Task** | Work is a scoped, budgeted, resumable and attributable unit — not a chat. |
| **Lease** | Capabilities are granted per task, not per app. A subagent inherits a strictly weaker lease. |
| **Effect** | File writes, commands, API calls, messages and desktop actions cross one recorded seam, with a declared compensation where reversibility is possible. |
| **Continuity** | A parked task holds no inference, tool or attention capacity. Its state, context and memory outlive the session and the machine. |

## What we are building

- **Agentic OS** *(in design)* — the runtime and control plane: task scheduling, capability providers, scoped leases, budgets, effect ledger, approvals and continuity.
- **Tessera** *(in design)* — the context and memory layer: makes large tool output searchable and analysable, preserves provenance, and resumes bounded state across sessions.
- **Workspace** *(planned)* — a fast native editor and agent workspace where the runtime meets code and everyday work.

Code is where we prove the model first, but the task, the lease and the effect ledger do not depend on what the work is. The same runtime is intended for software delivery, desktop and web work, and real operations. One lease, one budget, one record — wherever the effect lands.

## Built in the open

Everything here is early. Design notes, specifications, source and tests are published as they become ready.

- Website: [agenticoslabs.dev](https://agenticoslabs.dev/)
- GitHub: [github.com/agentic-os-labs](https://github.com/agentic-os-labs)
