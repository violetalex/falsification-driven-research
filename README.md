# Falsification-Driven Research

A **Claude Code skill** that enforces probe-driven falsification for research-style development: translating a paper / proof / theory into a runnable implementation, or building a new algorithm / paradigm that needs rigorous verification.

> 证伪驱动的研究开发：一套「探针驱动 + 撤回记录 + 判词分级 + 对抗复核」的方法学，适用于「把论文/证明翻译成可运行实现、或做需要严格对照的新算法/范式」的项目。

## What it enforces

| Mechanism | What it does |
|---|---|
| **Probe-driven falsification** | One falsifiable claim = one probe script (`probeNN_主题.py`). Every step asks "what result would falsify what I currently believe?" and runs that counterexample. |
| **Retraction log** | Every wrong result goes into `RETRACTIONS.md` (original claim + root cause + blast radius), never silently dropped. |
| **Graded conclusions** | Every conclusion carries an explicit grade — proved / verified / measured / new-result / open — and must never be overclaimed. Internal quantities are not external validation. |
| **Adversarial review** | Key conclusions are re-derived by an independent path, specifically hunting sign errors, circular arguments, and "definitional identities dressed up as discoveries." |

## Three traps it guards against

1. **Consistent ≠ correct** — a shared component (scattering table, matrix) broken in a blind spot passes every downstream check because they all use the same broken part.
2. **A definitional identity is not a discovery** — `A − B ≡ C` running once is not evidence; "truncation error decreases with depth" can be mere partial-sum convergence.
3. **Construct, don't judge** — a criterion must be able to exhibit a counterexample, otherwise "passing" is vacuous.

## Distilled from a real project

This skill is the methodology extracted from [ledger-kinetics](https://github.com/violetalex/ledger-kinetics) — a project that translated a Boltzmann–Grad limit proof (OpenAI Math #364) into a depth-truncated computational paradigm, verified against molecular dynamics. The full trace (probes, retractions, verdicts) is public there.

## Install (Claude Code)

User-scoped (available across all projects):

```bash
mkdir -p ~/.claude/skills
cp -r falsification-driven-research ~/.claude/skills/
```

Project-scoped (only within one repo):

```bash
cp -r falsification-driven-research <project>/.claude/skills/
```

## Contents

- `SKILL.md` — the skill definition: three principles, a 7-stage workflow, the four mechanisms, the three traps, and a file-structure convention.
- `LICENSE` — MIT.

## License

MIT
