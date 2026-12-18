---
title: Designing a Safe, Offline Lab to Study AI Agents
date: 2026-12-18 09:00:00 -0500
categories: [Security, AI]
tags: [cybersecurity, ai, containers, lab]
---

If you want to study how autonomous AI agents behave — how they explore a system, how they coordinate, how they react when something is in their way — you need to let them actually *run*. And the moment you do that, you have the same question a sysadmin has about any untrusted program: **what happens if it does something I didn't expect?**

This post is about the lab I built to study agents safely. Not the experiments themselves — just the containment: the design choices that let me run capable models doing open-ended things, without any of it being able to reach the outside world or leave a mess behind. If you're thinking about building something similar, these are the principles I'd start from.

## Principle 1: Assume the inner box will be escaped

I run each agent in its own container, but I don't *trust* the container to hold. Containers share the host kernel; isolation bugs happen. So the container is the convenience layer, and the real security boundary is a **virtual machine** wrapped around everything.

That's defense in depth: for something to actually matter, it would have to break out of the container *and* out of the VM. Designing as if the inner layer will fail is what makes the outer layer worth having.

![The lab's layers of containment](/assets/img/posts/lab-architecture.png)
_The container is for convenience; the VM is the boundary that counts; the host only watches._

## Principle 2: Watch from outside the boundary

The most important design decision: **the thing doing the watching lives outside the thing being watched.** All of my telemetry — what each agent runs, the processes it spawns, files it touches — is collected on the VM host side, not inside the containers.

If you log from inside the sandbox, anything that compromises the sandbox can also tamper with your logs. Move the observer to the other side of the trust boundary and that whole class of problem disappears. The agents can't see the monitor, can't feed it false data, and can't turn it off.

## Principle 3: No network, by default

Every container runs with networking fully disabled. The agents have no internet, no access to the host's network, no way to reach any other machine. The VM itself sits behind a default-deny firewall — nothing goes out unless I've explicitly allowed one specific thing (for example, a single model API endpoint, and only when a run actually needs it).

Default-deny is the only safe default. You whitelist the one path you need and drop everything else, rather than trying to enumerate everything you want to block.

## Principle 4: Least privilege inside the box too

Even though the container isn't my security boundary, I still lock it down — a weaker inner layer makes the whole stack easier to reason about. Each container runs:

- as an **unprivileged user**, never root;
- with **all Linux capabilities dropped**;
- with **no-new-privileges** set, so nothing can escalate via setuid;
- on a **read-only root filesystem**, with only a small writable scratch space.

None of this is exotic — it's standard container hardening. The point is to apply it deliberately, so the agent starts from the least power that still lets it do interesting work.

## Principle 5: Make every run reversible

Before each run, the VM takes a **snapshot**. After the run, I can revert to that exact clean state in seconds. Nothing an agent does to the VM persists unless I decide to keep it.

This changes how it feels to experiment. You stop being cautious about letting an agent try things, because "try things" has an undo button. Reversibility is what turns a scary sandbox into a usable one.

![The run lifecycle: snapshot, run, observe, revert](/assets/img/posts/lab-lifecycle.png)
_Every run is bracketed by a clean snapshot and a revert, so no state leaks from one experiment to the next._

## Principle 6: A kill switch you control from outside

There's a hard stop I can hit at any moment that pauses or kills every agent, and an out-of-band one that force-stops the whole VM and rolls it back. Crucially, it runs from the **host**, not from inside — so it works even if something inside is misbehaving.

Automated responses exist too, but they're human-in-the-loop by default: the system *proposes* a containment action (like pausing a specific agent), and a person approves it before anything happens. Nothing more aggressive runs on its own.

## Principle 7: Keep the whole thing offline

The lab lives on one machine, with no path to anyone else's systems or data. The only time it touches the internet is a short, firewalled window to build images — then it goes dark again. If an experiment goes sideways, the blast radius is one VM on my desk, and nothing beyond it.

## The stack

None of this needs anything fancy or expensive — that was a goal in itself. Keeping the pieces simple and the dependencies minimal makes the whole thing easy to run and, more importantly, easy to *audit*.

![The lab stack, layer by layer](/assets/img/posts/lab-stack.png)
_Boring on purpose — widely available tools so the parts you rely on for safety are ones you can reason about._

**Host & virtualization.** An ordinary host machine running a desktop (type-2) hypervisor — VMware, VirtualBox, or similar — which hosts a single Linux guest. I used an Ubuntu Server LTS image. The hypervisor matters because it gives you the strong boundary *and* the snapshot/revert feature for free.

**Per-agent isolation.** Rootless Podman with the `crun` runtime, one container per agent. Rootless means even the container engine runs as an unprivileged user. Each container gets the hardening from earlier: `--network none`, all capabilities dropped, `no-new-privileges`, and a read-only root with a small tmpfs scratch. Docker works too; the flags are the same.

**Network control.** `nftables` inside the guest with a default-deny egress policy. The only thing I ever punch through is a single destination a given run needs (say, one model API endpoint), and only for that run.

**The models.** This is the part most worth thinking through:
- **Local, open-weight models** served by [Ollama](https://ollama.com) are the default, because a local model needs *no internet* — which is what lets the whole lab stay offline. Practically, quantized models in the **~7B–13B** range run comfortably on a single consumer GPU (and slower on CPU), and Ollama makes them a one-line pull. You can assign a different model to each agent to compare how they behave.
- **Frontier hosted models** over an API (Anthropic, etc.) are an option when a run genuinely needs stronger reasoning. Mixing is fine — some agents local, some hosted — but anything hosted means that one allowed egress path, so it's a deliberate choice, not the default.
- The harness talks to both the same way: local models through Ollama's chat API, hosted models through their SDK.

**Harness & telemetry.** Plain Python — mostly the standard library — for both the agent loop and the host-side collector. For local models that don't ship native tool-calling, a simple **text protocol** works well: the model emits one command per turn and the harness runs it and feeds back the real output. Events land in **SQLite**, and a **dependency-free dashboard** streams them live over Server-Sent Events (no front-end framework). An **NTP-synced clock** keeps host and guest timestamps on one timeline, which matters when you're correlating events across the boundary.

**Safety controls.** Snapshots and reverts through the hypervisor's command-line tool, plus host-side kill scripts that can pause individual agents or hard-stop the entire guest.

The theme throughout is "boring on purpose": widely available tools, standard container hardening, and as little custom machinery as possible, so the parts you rely on for *safety* are ones you can actually reason about.

## Why bother with all this?

Because the interesting questions about AI agents — how they reason about their environment, how they behave in groups, how they fail — are exactly the questions you can only answer by letting them run freely. The containment is what buys you that freedom. Done right, you can be genuinely relaxed about what the agents try, because you've made "something unexpected" cheap to observe and trivial to undo.

If you're building an agent lab of your own and want to compare notes on the containment side, I'd be glad to hear from you.
