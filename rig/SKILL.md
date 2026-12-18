---
name: bio-inspired-agent-rig
description: "Apply bio-inspired multi-agent patterns - swarm intelligence, ant-colony stigmergy, immune systems, FadeMem selective forgetting, Boids flocking and recursive multi-agent - over the luoshi1239/bio-inspired-agent skill. Use when asked to 'design a multi-agent architecture', 'which bio-inspired pattern fits this', 'how should agents coordinate', 'add selective forgetting', or 'apply swarm intelligence to this pipeline'. The upstream skill is Chinese-language; this layer is the English RIG entry point."
---

# Bio-Inspired Agent (RIG layer over luoshi1239/bio-inspired-agent)

A directly usable Agent Skill covering six bio-inspired patterns, six design principles,
a practical operations manual, and a paper index: **swarm intelligence**, **ant-colony
stigmergy**, **immune systems**, **FadeMem selective forgetting**, **Boids flocking**, and
**recursive multi-agent**.

Upstream is Chinese-language (simplified) and MIT-licensed, from the Hermes Agent
Community. This layer is the English RIG entry point; the upstream skill remains the
reference text.

- Fork: `https://github.com/mrodgersjs-web/bio-inspired-agent` (fork of `luoshi1239/bio-inspired-agent`, MIT)
- Upstream pinned: `7182714`
- Upstream skill: `SKILL.md` at the repo root

## What it is for

Choosing an architecture for a multi-agent system by analogy to biology rather than by
guessing. Each pattern answers a different coordination question:

| Pattern | The question it answers |
|---------|------------------------|
| Swarm intelligence | How do many simple agents produce a collective result with no central controller? |
| Ant-colony stigmergy | How do agents coordinate by modifying a shared environment instead of messaging each other? |
| Immune systems | How does a system detect and respond to anomalies, including novel ones? |
| FadeMem selective forgetting | How does a system keep the useful part of its memory and drop the rest? |
| Boids flocking | How do agents stay together, separate and align without a leader? |
| Recursive multi-agent | How does a system's own output become its next input? |

## The RIG-relevant one: stigmergy

Stigmergy is the pattern this estate cares about most, because it is the mechanism
underneath every ICM toolkit installed here. Ants coordinate by leaving pheromones in
the environment; agents coordinate by leaving signals in the filesystem. The whole
`icm-*` family on this estate is a stigmergy implementation: shared state in files
instead of messages between agents.

When a task is "make agents coordinate without a coordinator", start with stigmergy
here, then read the matching pattern in the upstream skill.

## When to reach for it

- Designing a multi-agent architecture and the coordination mechanism is undecided.
- The current design has a central bottleneck (a router, a queue, a coordinator agent)
  and the question is whether it can be removed.
- You need a named pattern to argue from, with a paper index behind it.

## When not to

- Single-agent work, or a workflow with one obvious sequence. A plain script is right.
- The architecture is already chosen and you need implementation, not a pattern.
- You need it *now* and the upstream text is the only source. This layer orients; the
  upstream skill is authoritative.

## RIG gates (binding)

- **Gate-D.** This skill produces designs, not sends. But any design that ends in a
  publish, deploy, spend or external call stays `DRAFT_ONLY_AWAITING_MIKE` with
  `send_executed=false`. Source: `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** When a design is chosen, run the hosted `rig-s1gate` check on the
  design artifact before calling it finished. A classifier that cannot be reached means
  DEFERRED, never self-certified. Source:
  `~/.aside/u/0/doctrine/jev-and-verification.md`.
- **No secrets in a shared environment.** Stigmergy puts signals in a shared surface.
  Keychain names only; never print or store raw keys, and never put a credential in a
  pheromone, a trail, or a shared board. Source:
  `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** A chosen pattern is a design claim, not a measurement.
  Do not claim it works until it has been run. Source: `~/.aside/u/0/AGENTS.md`,
  "Done is proven by output/path/read-back".

## RIG traps

- **A pattern is a hypothesis, not a selection.** The upstream skill is explicit that a
  pattern is an orientation hypothesis and the observed constraints decide. Do not
  declare "we are doing swarm intelligence" because swarm intelligence is on a list.
- **Stigmergy without decay is a log.** If every signal persists forever, the
  environment becomes the bottleneck. The upstream patterns that work include
  forgetting; `sop-runner`'s `trails.log` decay is a live example on this estate.
- **The upstream text is Chinese.** This layer orients in English; quote the upstream
  skill when the precise wording matters rather than paraphrasing from this file.
- **These are not implementations.** The skill carries a design and an operations
  manual, not a runtime. Building it is a separate job.
- **Prefer the built thing when one exists.** The estate already ships working
  implementations of stigmergy coordination: `icm-scaffold`/`icm-sync` (momentrix),
  `sop-runner`, `PheroPath`. Read those before designing a new one.

## Files

| Path | What it is |
|------|------------|
| `SKILL.md` | Upstream's skill, in Chinese. The authoritative text |
| `rig/SKILL.md` | This layer, in English |

## Terms

- **Swarm intelligence** — collective behaviour from many simple agents with no
  central controller.
- **Stigmergy** — coordination through a shared environment rather than direct
  messages.
- **Pheromone** — the stigmergy signal left in the environment.
- **FadeMem** — selective forgetting as a memory strategy, not a bug.
- **Boids** — three local rules (separation, alignment, cohesion) producing flocking.
- **Immune system** — anomaly detection and response, including to novel threats.
- **Recursive multi-agent** — the system's output becomes its next input.

## Limits

- The upstream skill is a design reference with a paper index. It does not ship
  runnable implementations of the six patterns.
- The upstream text is Chinese-language. An English reader gets this layer's
  orientation plus the upstream skill; the upstream remains authoritative.
- The paper index is a citation list. It points at published work, which this layer
  has not independently re-verified.
- Patterns chosen from an analogy can be wrong for the actual constraints. That is why
  the upstream treats them as hypotheses.
- This layer documents and installs the skill. It does not host it; the fork is the
  source of truth for file contents.

## Sources

- `SKILL.md` — the upstream description: six bio-inspired patterns (bee swarm
  intelligence, ant-colony stigmergy, immune system, FadeMem selective forgetting,
  Boids, recursive multi-agent), six design principles, an operations manual, a paper
  index; version 1.0.0, author "Hermes Agent Community", license MIT
- `LICENSE` — MIT
- RIG gates | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `~/.aside/u/0/doctrine/models-and-secrets.md`; `~/.aside/u/0/AGENTS.md`
- Working stigmergy implementations on this estate | `~/Developer/stigmergy/SOP.md`,
  `~/Developer/stigmergy/PheroPath`, `~/Developer/momentrix-icm-kap`
- Fork provenance | <https://github.com/mrodgersjs-web/bio-inspired-agent> at `7182714`;
  upstream <https://github.com/luoshi1239/bio-inspired-agent> at `7182714`; both MIT
