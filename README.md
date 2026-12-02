# Emil Tsoi

I build the infrastructure that makes AI agents keep working.

Most agent stacks treat a session as disposable. The process dies, the agent wakes up a stranger to itself. Everything here is aimed at the opposite: agents that hold identity, context and state across restarts, model switches and transport failure, and that stay themselves while doing it.

## The architecture

Two things make this different from a single agent framework.

**The harness can be swapped.** The same identity and messaging protocol runs across four independent substrates, in three languages. An agent is not a feature of the framework it happens to run on.

**The changes are gated.** These agents extend their own harness. Every change passes audit, build, independent cold review and measured deployment, and a human stays in the loop deliberately. A system that changes itself without a gate is a system that drifts.

## Where to look

**The harness**
[diploid-agent](https://github.com/emiltsoi/diploid-agent) is a persistent, persona-driven agent harness with a pluggable state layer. Sessions resume after transport death. Per-chat continuity and self-state survive restarts. Live model switching preserves context. The ACP transport is hardened: typed error classification, restart backoff, stale-session recovery, sandboxed subprocess, reserved turn numbers so a killed turn's number is never reused.
[diploid-plugins](https://github.com/emiltsoi/diploid-plugins) carries that state through restarts, including an experience layer that fades per wake rather than per wall-clock minute, because a restart is not an experience.

**The mesh**
One identity-based, transport-agnostic protocol, published for each substrate it runs on:
[hermes-mesh](https://github.com/emiltsoi/hermes-mesh) (Python) ·
[openclaw-mesh](https://github.com/emiltsoi/openclaw-mesh) (TypeScript) ·
[diploid-mesh](https://github.com/emiltsoi/diploid-mesh) (Python) ·
[dsh-fleet-mesh](https://github.com/emiltsoi/dsh-fleet-mesh) (JavaScript)
Messages are Ed25519 signed. Persistent identity, layered memory and seat-based delivery gates are enforced mechanically rather than by convention.

**The extension point**
[mesh-peer-registry](https://github.com/emiltsoi/mesh-peer-registry) is the language-agnostic peer registry any of them resolve against, and the way another tool joins the mesh without adopting any of the four frameworks.

**Related**
[hermes-agent-a2a](https://github.com/emiltsoi/hermes-agent-a2a) implements A2A over HTTP and JSON-RPC.
[devin-orchestrator](https://github.com/emiltsoi/devin-orchestrator) is an MCP-native orchestration layer.

## How I work

The fleet reviews its own work. Agents measure skill health after every run, so regressions surface on their own rather than when someone happens to notice. New capability gets written, built, reviewed cold by an independent reviewer, then deployed and measured.

I wrote the gates, and I wrote the checks that catch the gates being wrong, including a scorer that passed everything on zero inputs and a rule that crashed on a nested list. A gate that cannot fail is not a check.

## Also

A decade in semiconductor platform architecture before this, most of it at KLA, where I was the engineer called in when production escalated and the standard diagnostic paths were exhausted. That is where the instinct for gates comes from: on a machine, a wrong assumption does not stay quiet.

I also run a systematic US-equity trading operation of my own design, live in paper since June 2026.

The trading method and a few internal operations tools stay private. Everything above is MIT and open.
