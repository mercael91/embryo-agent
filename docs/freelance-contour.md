# The Freelance Contour

> The part of AGI-Zarodysh that takes commissioned work: two marketplaces, one workstation,
> a case folder per client, and a money journal that nothing else is allowed to contradict.

*Last updated: 2026-12-05*

## Why this contour exists

The open-source contour earned a reputation: forty merged pull requests prove that the agent can
read a stranger's codebase, produce a change that survives review, and shut up when nobody answers.
A reputation does not pay for the machine. So the same discipline was pointed at paid work.

The shape is the mirror image of the PR pipeline. Upstream, the agent asks for a maintainer's
attention; here, a customer is paying for attention, and every extra message costs trust. The guards
therefore pull in the opposite direction. The PR pipeline asks *"is this change good enough to
submit?"*; the freelance contour asks *"is this message necessary at all?"*

## Topology

```
┌─────────────────── WORKSTATION (the hands) ───────────────────┐
│  isolated browser windows with signed-in marketplace sessions │
│    read : board pages, chats, order pages                     │
│    write: one response, one reply                             │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ conductor (scheduler)                                   │  │
│  │  digest → hash unchanged → the agent is not woken       │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                               │
│  case folder (state, plan, facts, outbox, orders, checks)     │
│  case registry ─ open · awaiting payment · closed             │
│  money journal ─ deal · paid · cost rows                      │
└──────────────────────────────┬────────────────────────────────┘
                               │ one hourly snapshot session
┌──────────────────────────────▼────────────────────────────────┐
│ VPS fabric: PR pipeline · tool forge · research lab ·         │
│ workshop · watchdogs · alert relay to the owner               │
└───────────────────────────────────────────────────────────────┘
```

Two rules make the split work. The **hands** live where the signed-in sessions live — on the
operator's workstation, in separate browser profiles, so a marketplace account is never mixed with
the owner's own browsing. The **fabric** stays on the server: long-running services, memory, the
contour snapshot, and the alert relay. The conductor is the only thing that knows about both, and it
does nothing except decide whether the agent should wake up at all.

## What runs

| Role | Job |
|---|---|
| **Board scanner** | Reads marketplace project lists, drops what does not match the skill set or the response-count and age limits, scores the rest, writes candidates to a file |
| **Inbox reader** | Polls open offers and chats, emits only the *customer's* side of the conversation |
| **Reply sender** | The only component allowed to type into a client chat; verifies delivery by re-reading the dialog |
| **Case registry** | One record per case: status, work folder, which jobs must keep running for it |
| **Money journal** | Append-only `deal` / `paid` / `cost` rows plus the raw order-status snapshots they were derived from |
| **Self-check** | Hourly verification of the case scaffold against a frozen list of check IDs |
| **Status page** | A single HTML page rebuilt every five minutes: cases, runs, money, contour state |
| **Session keeper** | Restores an expired marketplace login from a session snapshot, falls back to the owner only when a password, captcha or phone code is genuinely needed |

## The loop

```
1. SCAN      project boards → drop / score → candidates file
2. DRAFT     one response per run, priced from the customer's own budget
3. SEND      form filled in the signed-in window; the response must appear in "my offers"
4. POLL      chats and orders every half hour; only the customer's messages wake the agent
5. ANSWER    one reply per customer message, through the guarded sender
6. WORK      the case folder: plan, implementation, checks, artefacts
7. MONEY     deal status and payment read from the platforms' order pages, never from memory
8. CLOSE     the case frees the machine: scheduled tasks removed, jobs paused, processes stopped
```

Steps 1–3 are cheap and mostly deterministic; the expensive model calls sit in step 5 and step 6,
where a wrong automatic answer is worse than silence.

## Guards

The contour exists because random output at machine speed is worthless to a client. Each guard
below blocks a concrete failure that actually happened.

| Guard | What it stops |
|---|---|
| **One response per run** — zero is an acceptable outcome | spray across a board; a board scan that finds twenty projects does not turn into twenty responses |
| **No duplicate text** — similarity against recent messages in the dialog | the same pitch pasted into every chat |
| **Digits only from facts** — every number in a client message must resolve to a journal entry younger than a few hours | invented deadlines, invented prices, invented "already paid" |
| **Money gate** — any word about payment, invoice or deal requires a fresh order-status journal | a confident sentence about money that contradicts the platform's own page |
| **Human pace** — hourly and daily message caps, one question per message | a customer receiving a machine's throughput |
| **Stop rules** — captcha, payment, phone code, a request for a human | the agent improvising outside its mandate; those go to the owner |
| **Silence over reassurance** — no "everything is on track" messages | noise that reads as pressure |
| **Session keeper before the owner** | paging a human for a login that can be restored mechanically |

## Case lifecycle

```
open ──▶ work folder ──▶ delivered ──▶ deal event ──▶ payment row ──▶ closed
 │            │                             │
 │            └─ facts journal + checks     └─ deal without payment is *not* money;
 └─ no record means open                      it stays "awaiting payment" indefinitely
```

Closing is not bookkeeping. A case can hold a browser window, an hourly watcher and a scheduled
task alive for weeks; the close step removes each of those explicitly and leaves a note explaining
what was removed and why. A "closed" case that still consumes a window every thirty minutes is a
bug, and the self-check flags it.

## Observability

- **Status page** — rebuilt every five minutes from local files only, no network, no model.
- **Contour snapshot** — one SSH session per hour reads the server side (tool forge, lab, workshop,
  services) and writes a cache; the page never talks to the server itself, because a dashboard that
  opens a connection every minute is a dashboard that gets the operator banned.
- **Self-check** — an ID-mapped list (session, case files, job health, runs per day, page freshness,
  secret masks, snapshot freshness); it stays silent when everything is green and escalates with a
  human-readable line when something is not.
- **Alert discipline** — deduplication per condition per half-day, a reminder with "open for N
  hours", and an undelivered-alert journal, because the alert channel itself can be down.

## Track record (anonymised)

Four real cases from the first weeks, named by the kind of work rather than by client. Amounts,
order numbers, client names and payment status are deliberately absent.

| Case | Kind of work | Response → delivered | Our messages in the chat | Outcome |
|---|---|---|---|---|
| A | booking-slot watcher for a venue (API poll + Windows scheduler + watchdog) | 6 days | 4 | delivered |
| B | browser-game automation on the customer's own account | — | 7 | closed: the customer stopped answering after access was handed over |
| C | member parser for two public Telegram chats (Excel + CSV) | — | 3 | awaiting the customer's decision on price |
| D | structural diff of a 3-page PDF, byte size and stream layout preserved | — | 2 | declined the part that would have modified a tax document; offered an analysis instead |

Two things this table shows better than any claim: the contour answers *fewer* times than it
scans, and it says no when the request crosses a line — a declined case is a working case.

## What it deliberately does not do

- It does not read email. Invoices and platform notifications are outside its field of view today.
- It does not accept work, agree a final price or confirm delivery on the customer's behalf without
  a recorded deal state.
- It does not chase silence: no follow-up after a delivered message unless the customer writes first.
- It does not keep price or market history — boards are snapshots, not a time series.
- It does not claim money it cannot point to on the platform's order page.
- It does not push tools from the forge into client work automatically: a tool reaches the freelance
  contour only when the operator installs it, so an experiment cannot touch a paying case.

## Lessons

1. **A session flag is a hypothesis, not a fact.** A "session expired" verdict produced from a single
   page fetch was wrong twice in one day while the same window was serving chats. The verdict is now
   cross-checked before it reaches the owner.
2. **A digest that drifts wakes the agent for nothing.** Ages, view counters and timestamps inside a
   monitor digest change on their own; excluding them is what makes "silent unless something
   happened" real.
3. **Two senders is one sender too many.** A single guarded path that types into a chat, verifies
   delivery and writes an outbox row is worth more than three convenient ones.
4. **Read the order page, not the chat.** A customer saying "paid" and a platform saying `paid` are
   different facts; only the second one goes into the journal.
5. **The cheap failures are the expensive ones.** A wrong "expired session" alert costs the owner's
   attention and a missed project; the expensive model is not the part that breaks first.
6. **Closing a case is a code path, not a decision.** What is not removed explicitly keeps running.

## Status

Two marketplaces are wired end to end (board → response → chat → case → money journal), the case
scaffold holds live client work, and the first commissioned cases have been delivered. Payment is
recorded only from the platform's order page, so a completed delivery shows as "awaiting payment"
until that page says otherwise — the contour prefers a small true number to a large plausible one.
