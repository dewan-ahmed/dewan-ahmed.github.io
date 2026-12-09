---
title: "Why We Rejected Vendor Presets in Our Agent Preflight Tool"
date: 2026-12-09T00:00:00-04:00
author: Dewan Ahmed
excerpt: "I asked two AI agents how to make factory-doctor work out of the box with Devin, Factory.ai, and Cosmos. Their design review caught an exit-code clash, an invented check, and a cleaner vendor-neutral architecture before we wrote a line of code."
mermaid: true
header:
  teaser: "/assets/images/2026/vendor-neutral-agent-tools.png"
  og_image: "/assets/images/2026/vendor-neutral-agent-tools.png"
  og_image_alt: "Why We Rejected Vendor Presets: designing a vendor-neutral agent preflight tool"
tags:
  - ai
  - agents
  - architecture
  - software-engineering
  - open-source
---

When you build a vendor-neutral developer tool, the hardest design question shows up right after the MVP works: how do you make it easy to adopt out of the box for specific platforms without turning your clean core into a pile of vendor glue?

I ran into this exact question while evolving [factory-doctor](https://github.com/dewan-ahmed/factory-doctor), a small static CLI I've been building as a personal hobby project on my own evenings and nights. Written in V, it runs deterministic readiness and post-flight checks for coding agents. It started as a preflight tool (is git available, can the sandbox reach what it needs, are restricted endpoints actually blocked?). After an architectural gap analysis, we decided to extend it to post-flight checks too: catching deleted tests, added skip markers, and unexpected edits to CI workflows before an agent opens a pull request.

Then I asked a natural follow-up: **how do we make this work out of the box for people running Devin, Factory.ai, or Cosmos?**

Instead of jumping straight into code, I had one agent draft a design proposal and a second agent review it against actual vendor documentation. What happened next is a good example of why architecture reviews between agents — with a human steering the boundaries — catch design mistakes much cheaper than refactoring after a release.

## The first proposal: `init --preset` for every vendor

The first design looked reasonable on the surface. `factory-doctor` already has `AGENTS.md` rules that keep the core engine strictly vendor-neutral, so the proposal kept all vendor specifics out of the check runner and delivered them as embedded JSON starter configs via a new `init` command:

```sh
factory-doctor init --preset devin|factory-ai|cosmos --out factory-doctor.json
```

The idea was to embed three starter configs using V's `$embed_file` (the same mechanism `bootstrap init` already uses) and wire each one into two phases: `--phase preflight` at session start and `--phase postflight` before opening a PR.

```mermaid
flowchart LR
    U[User / Agent] -->|factory-doctor init --preset vendor| CLI[factory-doctor binary]
    CLI -->|writes embedded vendor JSON| CFG[factory-doctor.json]
    CFG -->|--phase preflight| PRE[Access + Tool + Denial Checks]
    CFG -->|--phase postflight| POST[diff + test_integrity + protected_paths]
    PRE --> R[Standard JSON Report]
    POST --> R
```

If I had been moving fast, I would have approved this and started opening PRs. The mechanism was clean, the core stayed vendor-neutral, and every preset could be validated in CI.

## What the review caught

The reviewing agent approved the `init` mechanism and rejected the vendor presets. Its core criticism was simple: **the three presets were 90% identical `generic` JSON wearing different vendor labels.**

Worse, once the reviewer checked how each runtime actually executes checks, three real integration bugs fell out of the proposal.

### 1. Factory.ai (Droid) has real hooks — and an exit-code clash

Factory's Droid supports real lifecycle hooks in `.factory/settings.json` or `hooks.json` (`SessionStart`, `Stop`, `PreToolUse`) and exposes `$DROID_PROJECT_DIR`. That part fits `factory-doctor` well.

The catch is the exit code contract:
- Factory's hook examples use **exit code `2`** to block an operation.
- `factory-doctor` returns **exit code `1`** when a check fails and **exit code `2`** when the config itself is invalid.

Wired together naively, the behavior flips completely upside down:

```mermaid
sequenceDiagram
    participant Droid as Factory Droid Hook
    participant FD as factory-doctor (today)

    Note over Droid,FD: Naive wiring (broken)
    Droid->>FD: Run postflight gate on Stop
    FD-->>Droid: Exit 1 (test_integrity failed!)
    Note right of Droid: Exit 1 != 2 -> does NOT block!

    Droid->>FD: Run with typo in config
    FD-->>Droid: Exit 2 (invalid config)
    Note right of Droid: Exit 2 -> blocks the agent!
```

A vendor preset JSON file could never fix that. The real fix belongs in the core CLI, and it is completely vendor-neutral: a single `--fail-exit-code N` flag that remaps check-failure exit codes (while leaving config errors distinct). A Factory integration guide can then pass `--fail-exit-code 2` explicitly.

### 2. Devin doesn't use pre-PR hooks

The first proposal described a Devin preset wired into "pre-PR hooks." That doesn't match how Devin actually runs.

Devin's environment setup uses repository setup commands and **blueprints** with named `lint` and `test` steps that Devin runs and inspects before committing. Calling it a hook misleads users about where to plug the command in. The real integration is adding `factory-doctor check --phase postflight` as a `lint` command in the blueprint (and noting that Devin's environment runs Ubuntu 22.04 x86_64 when choosing local denial-check paths).

### 3. Don't invent checks — and respect OSS/employer boundaries

The Cosmos row in the first proposal included an optional "OTLP local collector reachability check." The reviewer called it out immediately: nothing in the docs verified that Cosmos uses a local collector, so shipping that check in an "official-looking" preset would have been pure invention.

There was also a non-technical boundary worth respecting: Harness acquired Augment Code's Cosmos, and I work at Harness. Because `factory-doctor` is a personal MIT hobby project I build on my own evenings and nights, shipping a preset labeled "designed for" my employer's product is a policy and branding call for a human to make, not an agent to default into. Holding Cosmos out of the repo until both the integration points and branding boundary are clear was the right call.

### 4. Four smaller design bugs caught before coding

Once you look closely at a design doc, smaller rough edges stand out too:

- **Flag inconsistency:** The proposal used `--out`, while `factory-doctor bootstrap init` already uses `--output` / `-o`. Matching `--output` avoids a split CLI surface.
- **First-run failure trap:** If an embedded starter config includes placeholder targets (like an example internal host to deny) marked `"critical": true`, then running `init` followed immediately by `check` fails out of the box. Every placeholder check should ship with `"critical": false`, and unit tests should assert that.
- **Release coupling:** Embedding vendor hook configs inside a compiled binary means whenever a vendor changes its hook schema, you have to cut a new CLI release. Integration guides in `docs/integrations/` can be updated independently without touching the binary.
- **Output format for models:** For a `SessionStart` hook where an agent reads stdout directly, concise text output is often more useful than raw JSON — and using `--format json` in a guide shouldn't silently depend on an unshipped formatter issue.

## The architecture we landed on

Instead of baking vendor names into the binary, we split the problem cleanly along its real boundary:

1. **The binary stays 100% vendor-neutral.**
   - `factory-doctor init [--preset generic] [--output factory-doctor.json] [--force]` embeds only the `generic` starter config.
   - `--phase preflight|postflight` runs the right slice of checks at the right stage.
   - `--fail-exit-code N` lets any hook runner or CI system map check failures to the exit code it expects.
2. **Vendor integrations live as verified, doc-cited guides in `docs/integrations/`.**
   - `docs/integrations/factory.md`: wires `SessionStart` (`--phase preflight`) and `Stop` (`--phase postflight --fail-exit-code 2`) using `$DROID_PROJECT_DIR`, citing Factory's hook docs.
   - `docs/integrations/devin.md`: wires `--phase postflight` as a blueprint `lint` step, citing Devin's blueprint setup.

```mermaid
flowchart TB
    subgraph Core["factory-doctor binary (vendor-neutral)"]
        INIT["init --preset generic --output"]
        PHASE["check --phase preflight | postflight"]
        EXIT["--fail-exit-code N"]
    end

    subgraph Guides["docs/integrations/ (verified, doc-cited)"]
        FAC["factory.md<br/>hooks.json: SessionStart + Stop<br/>uses --fail-exit-code 2"]
        DEV["devin.md<br/>Blueprint lint command<br/>Ubuntu 22.04 x86_64"]
        CI["Standard CI<br/>GitHub Actions / JUnit"]
    end

    FAC --> PHASE
    FAC --> EXIT
    DEV --> PHASE
    CI --> PHASE
    INIT -. generates starter .-> PHASE
```

Comparing the runtime models side by side makes the separation obvious:

```mermaid
flowchart LR
    subgraph Factory["Factory.ai (Droid)"]
        F1[SessionStart hook] -->|preflight| F2[factory-doctor check --phase preflight]
        F3[Stop hook] -->|blocks on exit 2| F4[factory-doctor check --phase postflight --fail-exit-code 2]
    end

    subgraph Devin["Devin"]
        D1[Blueprint setup] -->|verify env| D2[factory-doctor check --phase preflight]
        D3[Blueprint lint step] -->|checked before commit| D4[factory-doctor check --phase postflight]
    end
```

## What made this review work

A lot of people use AI coding agents as a straight line from prompt to pull request. That works fine for well-specified bugs, but for architecture decisions it has a predictable failure mode: a single agent optimizes for making your idea sound plausible.

Putting a second agent in an explicit adversarial-review role changed the outcome completely:
- The first agent produced a clean, structured proposal with concrete CLI flags and a dependency plan.
- The second agent verified the runtime assumptions against vendor docs, caught the exit-code inversion on Droid hooks, flagged the invented Cosmos check, and pushed the vendor specifics out of the binary into `docs/integrations/`.
- Earlier in the same review cycle on `test_integrity`, the same back-and-forth caught that a naive `xit(` substring check matches `exit(`, `fit(` matches `retrofit(`, and `git diff` misses newly created untracked files before `git add -A`.

None of those catches required a huge framework or a complicated prompt. They came from treating design review as a real step before coding, insisting on verified facts over plausible-sounding presets, and keeping a human in the loop on product boundaries.

The revised plan is now tracked as small, focused issues on [factory-doctor](https://github.com/dewan-ahmed/factory-doctor) — starting with the core post-flight checks (`test_integrity`, `protected_paths`, `--phase`) and followed by `init`, `--fail-exit-code`, and the verified integration guides.
