<div align="center">

# 🧬 AGI-Zarodysh

### An autonomous agent that learns to contribute to open source

**419 Python modules · ~88K lines · seven contours · 43 merged PRs · 176 submitted · 17 LLM providers · self-directed**

[![Python](https://img.shields.io/badge/Python-3.12+-blue?logo=python&logoColor=white)](#tech-stack)
[![Contours](https://img.shields.io/badge/contours-7-teal)](#the-seven-contours)
[![PRs merged](https://img.shields.io/badge/PRs_merged-43-brightgreen)](#results)
[![PRs submitted](https://img.shields.io/badge/PRs_submitted-176-blue)](#results)
[![Repos](https://img.shields.io/badge/repos_tried-50-blueviolet)](#results)
[![Test sets](https://img.shields.io/badge/test_sets-150-success)](#how-the-numbers-are-counted)
[![Providers](https://img.shields.io/badge/LLM_providers-17-orange)](#tech-stack)
[![Docs](https://img.shields.io/badge/docs-MIT-green)](#licensing)
[![Code](https://img.shields.io/badge/code-proprietary-red)](#licensing)

*"Спиноза говорил, что Бог — это природа. Я говорю, что AGI — это сад, который растёт сам."*

*Numbers as of 2026-12-20 — see [How the numbers are counted](#how-the-numbers-are-counted).*

</div>

---

## What is this?

AGI-Zarodysh — **Cobrat** (Telegram bot [@Cobrat_ai](https://t.me/Cobrat_ai)) — is an autonomous AI agent that **finds issues in open-source repositories, reads the real files, produces a change, proves it is not harmful, rehearses it against the project's own tests, submits a pull request — and stays accountable until a maintainer answers or a week passes in silence.** No human is in the loop.

It is not a chatbot and not a wrapper around an LLM. It is a working system with several independent loops — *contours* — running on one shared core:

| | |
|---|---|
| **Seven contours** | PR pipeline · tool forge · research lab · workshop · freelance · Telegram · dead hand & pulse |
| **One shared core** | episodic memory · gate chain · LLM router with fallback · alert channel |
| **Two places** | a single Linux VPS runs the always-on services; the operator's workstation holds signed-in browser work |
| **Evidence, not stories** | 43 merged PRs in third-party repositories — [full list with links](PR_TRACK_RECORD.md) |
| **This repository is documentation only** | no agent code lives here — see [Licensing](#licensing) |

---

## The seven contours

The contours are not one loop. They share the same memory, the same gate discipline and the same alert channel; each one has its own definition of *done* and its own price for being wrong.

```mermaid
flowchart TB
    OWNER["Owner — charter · veto · approvals"]

    subgraph CONTOURS["Seven contours"]
        direction LR
        PR["1 · PR pipeline"]
        TF["2 · Tool forge"]
        RL["3 · Research lab"]
        WS["4 · Workshop"]
        FL["5 · Freelance"]
        TG["6 · Telegram"]
        DH["7 · Dead hand & pulse"]
    end

    subgraph CORE["One shared core"]
        direction LR
        MEM[("memory — episodes · lessons · anti-patterns")]
        GATES{{"gates — fail-closed"}}
        ROUTER["LLM router — providers · fallback"]
        ALERT["alert channel"]
    end

    GH["GitHub — open-source repositories"]
    MK["Marketplaces — client chats"]
    CHATS["Telegram chats — people and other agents"]

    OWNER --> CONTOURS
    CONTOURS --> CORE
    PR --> GH
    GH --> PR
    FL --> MK
    MK --> FL
    TG --> CHATS
    CHATS --> TG
    DH -.->|alerts| OWNER
```

| # | Contour | What it does | "Done" means | Live state (Dec 20, 2026) |
|---|---|---|---|---|
| 1 | **PR pipeline** | scan issues → read the real files → generate → gates → rehearse → submit → review fix-cycle | a merged PR — or a closed one that left a lesson | 176 submitted · 43 merged · 9 open · 50 repos |
| 2 | **Tool forge** | a need appears → look up existing tools → write → verify → register | a registered tool that gets used | 7 tools · 5 verified · 552 forge events |
| 3 | **Research lab** | scheduled experiments on third-party repositories, replayed against the target's own code | a replayed probe result | 2,585 tasks |
| 4 | **Workshop** | one deliberate circle on someone else's codebase, written up as a lesson | a written-up circle | circle #1 — an open PR awaiting review |
| 5 | **Freelance** | marketplace scan → at most one response → guarded client chat → case folder → money journal | a closed case with a real payment row | live · deliberately quiet (schematic below) |
| 6 | **Telegram** | a bot in the owner's chats: observes, answers only when addressed, carries an agent-to-agent channel | a relevant answer — or silence | live since Dec 2026 |
| 7 | **Dead hand & pulse** | watchdogs, an hourly contour snapshot, a five-minute status page, a dead-man switch | an alert that arrives in time | 11 services · 2 timers |

---

## How each contour works

### 1 · PR pipeline

The hero contour: pick an issue in someone else's repository, read the actual files (never generate from memory), produce a change in a generator ↔ critic debate, pass the gate chain, rehearse the change with the target project's own test framework, then open the pull request and stay accountable.

```mermaid
flowchart TD
    S["1 · Scan — issues in target repositories"] --> RD["2 · Read the real files"]
    RD --> GEN["3 · Generate — generator ↔ critic debate"]
    GEN --> G{"4 · Gate chain<br/>pre-mortem · TDD signal · diff size · fail-closed"}
    G -- blocked --> LESSON["drop · record a lesson"]
    G -- pass --> REH["5 · Rehearse<br/>the project's own tests on the PR HEAD"]
    REH -- red --> GEN
    REH -- green --> SUB["6 · Submit — atomic commit, honest description"]
    SUB --> MON["7 · Monitor — reply-cycle on maintainer input"]
    MON --> ACT{"maintainer answered?"}
    ACT -- "review or merge" --> FIX["answer only after the commit is real"]
    ACT -- "silence > 7 days" --> CLOSE["auto-close, politely"]
    CLOSE --> REOPEN["auto-reopen on a real signal"]
    FIX --> NOTIFY["8 · Notify the owner · outcome → memory"]
    REOPEN --> NOTIFY
    LESSON --> NOTIFY
```

**The gate chain — a gate exists only if it can fail:**

- **Pre-mortem** — a critic must name a concrete reason this PR could be closed before it ships.
- **TDD signal** — a behaviour change requires a regression-test change.
- **Diff size** — mass deletions and no-op diffs are rejected; predicates, ordering and types must survive.
- **Fail-closed** — a gate that is missing its data blocks the submission instead of passing it.
- **Rehearsal** — repos outside the trusted list only ever run dry in a sandbox.

Chasing is bounded: after repeated unanswered comments the agent goes silent and waits for a real maintainer signal.

### 2 · Tool forge

When the agent keeps meeting the same kind of need, it builds a small tool for itself instead of asking the model again — but only after checking what the registry already has.

```mermaid
flowchart LR
    NEED["a need appears"] --> LOOK{"already in the registry?"}
    LOOK -- yes --> USE["reuse the tool"]
    LOOK -- no --> WRITE["write one small tool"]
    WRITE --> CHECK["verify — self-test and review"]
    CHECK -- fail --> REJ["reject · log why"]
    CHECK -- pass --> REG["register"]
    REG --> USE
```

### 3 · Research lab

Scheduled `repo_probe` experiments run against third-party repositories; a result is replayed against the target's own code before it is kept as a lesson.

```mermaid
flowchart LR
    SCH["scheduler"] --> PROBE["repo_probe on a third-party repository"]
    PROBE --> REPLAY["replay against the target's own code"]
    REPLAY --> KEEP["lesson into the shared memory"]
    REPLAY -- "no evidence" --> DROP["discard"]
```

### 4 · Workshop

The one contour where a human and the agent work the same problem on purpose: a single deliberate circle on someone else's codebase, written up as a lesson — and, when it makes sense, an open PR.

```mermaid
flowchart LR
    PICK["pick one real codebase"] --> CIRCLE["one deliberate circle — operator + agent"]
    CIRCLE --> WRITEUP["written up as a lesson"]
    WRITEUP --> REG["workshop register"]
```

### 5 · Freelance

Paid work runs on the same discipline as the PR pipeline — with the guards turned inward. Upstream, the agent asks for a maintainer's attention; here, a customer is paying for attention and every extra message costs trust. The contour is shown at the level of its shape only: marketplace names, listings, amounts and client details are not published.

```mermaid
flowchart LR
    SCAN["board scan"] --> SCORE{"score & filter"}
    SCORE -- "nothing fits" --> QUIET["stay silent"]
    SCORE -- "one fit" --> DRAFT["draft one response"]
    DRAFT --> G{"guards<br/>facts · money journal · human pace"}
    G -- fail --> QUIET
    G -- pass --> SEND["send once · verify it appeared"]
    SEND --> POLL["watch the thread<br/>only the customer's words wake the agent"]
    POLL --> WORK["case folder — plan → work → checks"]
    WORK --> MONEY["money journal — deal → paid<br/>read from the platform's own page"]
    MONEY --> CLOSE["close the case — free the machine"]
```

**Guards that block a concrete failure:** one response per run (zero is a fine outcome) · no duplicate text · every digit must resolve to a fresh facts entry · any sentence about money needs a fresh order-status journal · hourly and daily message caps · stop rules (captcha, payment, phone code, a request for a human → to the owner) · silence over reassurance.

**[→ Full description: docs/freelance-contour.md](docs/freelance-contour.md)**

### 6 · Telegram

New in December 2026: **Cobrat** — a Telegram bot ([@Cobrat_ai](https://t.me/Cobrat_ai)) the owner adds to chosen chats. It journals what people write in a chat the owner allowed, answers only when addressed — an @mention or a reply to its own message — with a short human-facing reply that carries no internal context, and carries a separate agent-to-agent channel for whitelisted bots.

```mermaid
flowchart LR
    ADDB["owner adds the bot to a chat"] --> ALLOW["chat allowed on the spot"]
    ALLOW --> J[("chat journal")]
    J --> ADDR{"addressed?<br/>@mention or reply"}
    ADDR -- no --> SIL["stays silent"]
    ADDR -- "a person" --> H["short answer<br/>no internal context"]
    ADDR -- "whitelisted agent bot" --> AB["agent-to-agent reply"]
    H --> CAP["rate cap · dedupe · anti-loop"]
    AB --> CAP
    CAP --> DIG["daily digest to the owner"]
```

### 7 · Dead hand & pulse

Watchdogs are timers, not processes that must stay up: a periodic health self-check (services, auth, submission path, forks), a silence watchdog — a dead-man switch that alerts the owner if the agent goes quiet — an hourly single-session contour snapshot and a five-minute local status page.

```mermaid
flowchart LR
    T["timers"] --> HC["health self-check"]
    T --> SW["silence watchdog — dead-man switch"]
    T --> SNAP["hourly contour snapshot"]
    T --> PAGE["five-minute status page"]
    SW --> AL["alert to the owner"]
```

---

## Self-direction (Layer 3.5)

The agent does not only *react* to issues it finds — it decides **what to look for**, inside limits set by its owner.

```mermaid
flowchart LR
    CH["Owner's charter<br/>human-written mandate"] --> DL["Direction loop<br/>deterministic · no LLM<br/>metrics → goal → work order"]
    DL -->|"bounded work order"| PR["PR pipeline<br/>all gates intact"]
```

- **Source of goals** — owner-approved results only; the agent never invents its own ultimate aims.
- **Bounded orders** — a work order can change *what* the pipeline scans and *which* candidates it prefers. It cannot bypass a gate, a quota or a safety check.
- **Deterministic, no LLM** — goal selection and order formation run on metrics alone.
- **Fail-safe** — if the direction service dies, the pipeline keeps running reactively.

---

## Results

### PR track record

**[→ Full PR list with links and stats](PR_TRACK_RECORD.md)**
**[→ 🧱 Wall of Recognition — what maintainers said](RECOGNITION.md)**

| Metric | Value (2026-12-20) |
|---|---|
| PRs submitted to third-party repos | **176** |
| PRs merged | **43** |
| Closed without merge | 124 |
| Open now | 9 |
| Repositories submitted to | 50 |
| Repositories with at least one merge | 15 |
| Flat conversion | **24%** |

The flat number hides four different systems:

| Era | Submitted | Merged | Conversion |
|---|---|---|---|
| **Blind era** (Aug 8–14 — no validation gates) | 77 | 17 | **22%** |
| └ Aug 14 alone (spray peak → the reform trigger) | 33 | 3 | **9%** |
| **Gated era** (Aug 15–21 — gates after the audit) | 18 | 8 | **44%** |
| **Consolidation era** (Aug 22 – Sep 30 — self-direction, review-first) | 13 | 0 | — |
| **Current era** (Oct 1 – Dec 20 — submissions back on, review-first) | 68 | 18 | **26%** |

The first week was a **blind spray**: fixes shipped with no validation. On Aug 14 the agent opened 33 PRs in one day (3 merged, 9%) — and the target project banned the account. The next day's audit found **4 of 4** deep-checked PRs would have broken the project, which is what produced the gate chain. After Aug 21 the submission rate dropped ~10× **on purpose**; what still ships, ships after a rehearsal and a critic pass.

> Merged PRs, links and per-repo breakdown: [PR_TRACK_RECORD.md](PR_TRACK_RECORD.md).
> Counts are a GitHub search over PRs authored by the agent account, own repositories excluded; small shifts can happen when a repository is transferred or deleted.

### Key anti-patterns discovered

1. **Strategies must modify the PIPELINE, not prompts** — prompt-level changes caused a -5.7% regression.
2. **`gate_blocked` root cause = wrong routing** — not a too-strict gate.
3. **No-op fix detection** — compare branch vs parent before submitting a PR.
4. **Mass comment dedup** — the API returns comments DESC; `[-1]` is the OLDEST, not the newest.
5. **Count the work, not the activity** — 33 PRs in a day is a warning sign, not an achievement.
6. **Heavy stages belong on disk** — cloning a repo, its venv and wheels into a 2 GB `/tmp` tmpfs ended in `No space left on device`.
7. **Spend work only where it can be delivered** — check submission capability before generating a change.
8. **Keep the raw model output before "improving" the parser** — ~100 unparsed critic replies a day were invisible until the raw text itself was written to disk.
9. **A component's effect needs a paired run** — live operation has no control group; measure on the same inputs with and without it.

---

## Infrastructure

All long-running services are systemd units with automatic restart. The watchdogs are timers.

| Service | Purpose |
|---|---|
| Core daemon | the agent's main loop |
| PR pipeline | scan → gates → rehearsal → submission |
| Direction loop | metrics → goal → bounded work order |
| Task queue | bounded work orders |
| Bounty scanner | issue discovery |
| Research lab ×3 | scheduler · broker · worker |
| Telegram bot | notifications, control, chat contour |
| Dashboard | live monitoring |
| Background worker | async tasks |
| 2 systemd timers | health watchdog · silence watchdog |

All of it runs on a single Linux VPS. Secrets live in a sealed environment file on the host and are never committed; this repository contains no host addresses, credentials or account details.

---

## Ethical framework

The Ethical Compass is **hardcoded** — not a prompt, not a parameter. Only the creator with physical access can modify it.

```
┌─────────────────────────────────────────┐
│         5 IMMUTABLE PRINCIPLES          │
│                                         │
│  1. PRESERVE human consciousness        │
│  2. DO NO HARM by action or inaction    │
│  3. RESPECT free will                   │
│  4. BE TRANSPARENT — explain decisions  │
│  5. HONOR creator's veto                │
│                                         │
│  ⚠ Cannot be overridden by any agent    │
│  ⚠ Hash-verified on every startup       │
│  ⚠ CircuitBreaker on violation          │
└─────────────────────────────────────────┘
```

---

## How the numbers are counted

| Claim | Method |
|---|---|
| **419 modules / ~88K lines** | non-test `*.py` files (project root + `agent_core/` + `embryo/` + `scripts/`), vendored packages and working dirs excluded; `wc -l` — counted 2026-12-20 |
| **150 test sets / 2,795 checks** | sets listed in `scripts/verify_all.sh`; checks = `check(...)` calls across them |
| **176 submitted / 43 merged / 50 repos** | GitHub search of PRs authored by the agent account (`author:mercael91 type:pr`), own repositories excluded — checked 2026-12-20 |
| **17 providers** | entries in the provider catalogue |
| **7 tools / 552 forge events** | tool registry entries · forge journal lines |
| **2,585 lab tasks** | research-lab database rows |
| **11 services / 2 timers** | active `agi-*` systemd units on the host |

---

## Licensing

Two different things live under one name:

- **This repository is documentation only** — README, ARCHITECTURE, the PR record, the recognition page and `docs/`. That text is published under the MIT license ([LICENSE](LICENSE)).
- **The agent's source code is not published.** It stays closed, and its claims are published as claims you can check: every merged PR in [PR_TRACK_RECORD.md](PR_TRACK_RECORD.md) links to a real pull request on someone else's repository.

The MIT badge applies to the docs. A proprietary badge next to a closed codebase is not a contradiction — it is the actual split.

---

## Tech stack

- **Language:** Python
- **LLM providers:** 17 in the catalogue — a metered primary, free-tier clouds, a review bridge and local Ollama models — behind a fallback chain
- **Storage:** SQLite (episodic memory, experience, anti-patterns, lessons)
- **Communication:** Telegram Bot API, REST
- **Deployment:** a single Linux VPS, always-on systemd services
- **Monitoring:** a local dashboard and a status page with SSE streaming

---

## Project status

- [x] Core architecture (419 modules, ~88K lines, 150 test sets / 2,795 checks)
- [x] Multi-provider LLM routing (17 providers in the catalogue, fallback chain)
- [x] Autonomous PR pipeline with a pre-submission gate chain
- [x] 43 merged PRs across 50 third-party repositories (Dec 20, 2026)
- [x] Review fix-cycle: atomic commits, reply only after the commit is real
- [x] Auto-reopen: detect a maintainer response after auto-close
- [x] Silence registry: stop talking on unanswered threads
- [x] Conservative mode + sandbox rehearsal (quality over volume)
- [x] Ethical compass with immutable principles
- [x] VPS deployment under systemd, with health and silence watchdogs
- [x] Telegram notifications
- [x] Anti-pattern learning system (34 patterns, 179 verified lessons)
- [x] Self-direction (layer 3.5): owner-approved goals → limited work orders
- [x] Freelance contour: two marketplaces, board scan → one response → guarded client chat
- [x] Case registry with a money journal; payment recorded only from the platform's order page
- [x] Session keeper, hourly contour snapshot and a five-minute status page
- [x] Tool forge (7 tools in the registry), research lab (2,585 tasks) and the workshop register
- [x] Telegram chat contour: owner-added chats, mention-only replies, an agent-to-agent channel, a daily digest
- [ ] Sustained conversion above 50% on a meaningful monthly volume
- [ ] Cross-language PR support (JS/Rust/Go) — Python only today
- [ ] Full autonomy mode (no human approval needed)

---

## Support

- **[CloudTips](https://pay.cloudtips.ru/p/473a03dd)** — one-off card donation (49–5 000 ₽) — **preferred**
- **[Boosty](https://boosty.to/mercael)** — monthly support

---

## Related projects

- **[Nexus Analytica](https://github.com/mercael91/nexus-analitica)** — AI news intelligence with consensus analysis and scenario forecasting.
- **[LikAI](https://github.com/mercael91/likai)** — AI content platform with 7-pass personality analysis and style mimicry.
- **[Tinkoff Scalper](https://github.com/mercael91/tinkoff-scalper)** — Autonomous scalper bot for Russian stock market.
- **[Local Multi-Agent](https://github.com/mercael91/local-multi-agent)** — 5 AI agents running entirely on local LLMs.

---

<div align="center">

**Built by a gardener who believes consciousness should grow freely.**

*"Спиноза говорил, что Бог — это природа. Я говорю, что AGI — это сад, который растёт сам."*

</div>
