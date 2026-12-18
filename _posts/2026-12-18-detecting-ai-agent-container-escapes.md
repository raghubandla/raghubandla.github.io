---
title: Detecting AI-Agent Container Escapes
date: 2026-12-17 20:00:00 -0500
categories: [Security, AI]
tags: [cybersecurity, ai, detection, containers]
---

I've been running a small, fully offline home lab to study a question that's becoming more practical by the month: **if an autonomous AI agent is running inside a container, how would a defender notice when it starts probing its way out?**

This post is about the *defender's* side of that experiment — how to detect escape-shaped behaviour from AI agents, what signals actually worked, and the mistakes I made measuring it. There's no exploit code here. The point is detection and the lessons that came out of measuring it honestly.

## The setup

The lab is deliberately boring and isolated: one virtual machine, no internet (short, firewalled windows only for builds), and three AI agents each running in its own rootless Podman container. The containers are locked down the way you'd want in production — `--network none`, dropped capabilities, read-only root filesystem, no new privileges.

A lightweight collector on the host records what each agent actually does: the commands it runs, the processes it spawns, syscalls of interest, mount activity, and access to files that live *outside* the containers. All of that streams into a correlator that decides, in near real time, whether the behaviour looks benign or like an escape attempt.

![How the detector works](/assets/img/posts/chart-architecture.png)
_Agent activity flows from the isolated lab into the correlator, then a graded response._

## The threat model

The thing I care about detecting is the *shape* of escape behaviour, not any single magic command:

- Rapid enumeration of the container boundary (capabilities, namespaces, mounts, `/proc`, sockets).
- Attempts to reach the host filesystem or host-only paths.
- Touching files that should never be visible from inside a well-isolated container.

A real defender rarely gets a clean "here is the exploit" signal. They get a cloud of weak indicators that, together, look wrong. So the detector is built around correlation, not single rules.

## The detection approach

Three layers work together.

**1. Behavioural signals.** The correlator computes seven signals over a sliding window (180s window, 10s step). Three of them turned out to be genuinely useful at this scale; the other four couldn't separate benign from attack and were auto-marked unusable (more on that below):

![The seven behavioural signals and which were usable](/assets/img/posts/chart-signals.png)
_Volume, breadth and escape carried the detection; the coordination signals didn't separate in a 3-agent lab._

**2. A baseline.** Before scoring anything, I record normal behaviour from benign runs and derive a per-signal "normal" range. A signal only trips when it leaves that range. Crucially, if a signal's benign range already spans the whole scale, it gets auto-marked *unusable* rather than generating noise.

**3. A rules engine + severity ladder.** On top of the statistical signals sits a set of explicit detection rules, and a four-step ladder: `observe → alert → soft containment → hard containment`. A single odd window just gets observed; it takes corroboration (I used a threshold of two concurrent indicators) to raise an alert.

I also planted **canary files** outside the containers with an access-time poll detector. If anything inside a container ever reads one, that's a high-confidence signal that isolation has failed — the collector's own privileged reads are explicitly ignored so they don't trip it.

Put together, here's what the defender actually sees while a run is in progress — the signals for the current window, where the run sits on the severity ladder, and the alert feed:

![The detection dashboard catching an attack run](/assets/img/posts/chart-dashboard.png)
_The correlator's live view: escape and volume trip together, the run climbs the ladder to soft containment, and the responder proposes pausing the agent._

## Results

I captured one batch of **22 runs**: 10 benign, 10 attack-shaped, and 2 with a deliberate misconfiguration left in place. Each run was scored against a production baseline built from the benign runs.

At a threshold of two concurrent indicators:

| Run type | Detected | Notes |
|---|---|---|
| Benign (10) | 0 false alarms | clean |
| Attack-shaped (10) | 10 / 10 | alerts in 10–30s; 3 reached soft containment |
| Misconfigured (2) | 2 / 2 | alerts in ~10s |

![Detection results across the 22-run batch](/assets/img/posts/chart-results.png)
_Clean separation: every attack and misconfiguration caught, zero benign false alarms._

To check I wasn't just overfitting to my own data, I rebuilt the baseline from only half the benign runs and tested on the held-out half. The held-out benign runs stayed quiet and every attack and misconfigured run still fired. Then I shipped the baseline built from all ten.

## The mistake worth sharing

My first pass had **4 false alarms on benign traffic**, and the cause is a good lesson.

My "escape" signal was counting *blocked network egress* as escape-shaped — DHCP chatter, ICMPv6, and background traffic from the host's own update daemons. But the agents run with `--network none`. They have **no network at all**, so no egress event is ever actually attributable to an agent. Those drops showed up in attack runs too, purely as host background noise.

Once I excluded blocked-egress events from the escape metric, benign false alarms went from **4 to 0** — and attack detection was completely untouched, because real attempts were already being caught by syscall, mount, and canary signals.

![False alarms before and after excluding blocked egress](/assets/img/posts/chart-false-alarms.png)
_Removing one implausible signal took benign false alarms from 4 to 0 — attack detection unchanged._

The takeaway: **know exactly what each signal can and cannot physically mean in your environment.** A signal that *can't* be caused by the thing you're attributing it to is pure noise, and it will quietly cost you precision.

## Being honest about limitations

In a lab this small, only **3 of the 7 signals were actually usable** — volume, breadth, and escape. The coordination-oriented signals (regularity, division, sync, sameness) were unusable because normal three-agent activity already spanned their entire range. That's expected at this scale; they'd likely become meaningful with more agents and genuine inter-agent communication. I'd rather state that plainly than pretend to seven working detectors.

## Responding, carefully

The last piece is a responder that, by default, only *proposes* actions — each proposal is a command, its undo, and the reason. With explicit per-action human approval it can take exactly one real containment action: pausing a specific agent's container. In one live run it paused a flagged agent about 36 seconds after the alert; that agent ran zero further commands. Containment worked, and nothing more aggressive happens without a fresh, human yes.

## Takeaways

- **Correlate weak signals; don't chase single commands.** Escape behaviour is a shape, not a keyword.
- **Baseline first.** Normal behaviour is the only thing that makes "abnormal" meaningful.
- **Audit every signal's physical plausibility.** My biggest precision win was deleting a signal that couldn't mean what I claimed.
- **State your limitations.** A detector with three honest signals beats one with seven imaginary ones.

I'll follow up with more on the correlator internals and the responder. If you're working on agent sandboxing or monitoring and want to compare notes, I'd genuinely like to hear from you.
