```text
  ___  ____  ____ ___ _____  __        _____  ____  _  ______
 / _ \|  _ \| __ )_ _|_   _| \ \      / / _ \|  _ \| |/ / ___|
| | | | |_) |  _ \| |  | |    \ \ /\ / / | | | |_) | ' /\___ \
| |_| |  _ <| |_) | |  | |     \ V  V /| |_| |  _ <| . \ ___) |
 \___/|_| \_\____/___| |_|      \_/\_/  \___/|_| \_\_|\_\____/
```

# Alan Chu

Student developer building tools for engineering with AI coding agents.

I care about what happens *around* the model: clear requirements, bounded
permissions, explicit implementation contracts, independent verification and
evidence a person can check before anything ships.

### Selected work

| Project | What it is |
|---|---|
| [agentic-engineering](https://github.com/orbitworksstudio-alanchu/agentic-engineering) | A contract-driven verification harness for agent-assisted changes, plus an `AGENTS.md` covering fourteen engineering principles. Dependency-free Python, a reproducible six-scenario demo, CI. |
| [agent-handoff](https://github.com/orbitworksstudio-alanchu/agent-handoff) | Verifiable checkpoints for handing work between coding sessions: verification recorded by running checks, content-addressed records, and drift detection when work resumes. |
| [context-lab](https://github.com/orbitworksstudio-alanchu/context-lab) | Deterministic toolkit for choosing which files a coding agent sees: context manifests, explained BM25 ranking, duplicate detection, versioned context packs and transparent evaluation. |

### How I work

```text
requirements  →  contract  →  one writer  →  independent verification
      →  evidence  →  handoff  →  human review  →  integration
```

- Write down what "done" means before any code is written.
- Give agents the least access that does the job.
- Treat "the tests pass" as a claim until something independent checks it.
- Keep a person accountable for what is published.

### Currently exploring

Agent harness engineering · context engineering · multi-agent coordination ·
automated testing and review · reproducible research · developer tooling

### A note on how these projects are made

My public projects are built through AI-assisted engineering. I set the
direction, requirements and constraints and decide what gets published; AI
coding agents write much of the implementation. Each repository says exactly
how it was made, including what I have and have not reviewed myself.
