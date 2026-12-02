# AI Finance Operations Team

A hosted controller that runs a one-person finance function's recurring work on a schedule with Claude, plus a lead-and-workers agent design for the daily loop and the monthly close.

> Case study. The code is private; this repo describes the work.

## The problem

Finance at a crypto payments company was one person. The recurring work did not shrink with headcount: a monthly close on a business-day calendar, weekly spend and gas reports, payment verification, reconciliations, and a morning sweep of inboxes, chat and the task tracker that took about an hour a day.

Automation had grown piecemeal. By the time of an audit there were scheduled jobs in three places (a hosted worker, cloud agent triggers, and local tasks on a laptop), finance scripts in several repos, and more than one agent writing to the same task tracker, which caused collisions. Nobody could say from one place what was supposed to run, what actually ran, and what silently stopped.

The problem was not missing pieces. It was too many overlapping pieces with no single owner and no evidence of what had run.

## What I built

**The Controller** (live): a long-running Python worker that hosts Claude through the Agent SDK and runs finance flows on a schedule whether or not anyone's laptop is on.

- A **registry** declaring every flow, analysis and check: its domain, trigger, owner, the tools it may use, the things it must never do, and the audit assertion (completeness, accuracy, existence, valuation, reconciliation, authorization) each check provides evidence for.
- A **store** in Postgres recording fact: runs, check results, findings, obligations, overrides, and an append-only, hash-chained audit log.
- **Connectors** to the ERP, the corporate card platform, the BI tool, Drive, mail, chat and GitHub, each with explicit read/write boundaries.
- **Flows** in production: close-final detection that advances a close state machine, a spend cache, and a weekly gas-spend report with per-chain transaction counts. Others (daily digest, AP intake routing, transaction auto-coding) are built and waiting on access grants.
- A **chat front door** of slash commands only, scoped to the channel they are run from.

**The close preparation layer** (built, deliberately off): bank reconciliation matched line by line, proposed GL coding for every unbooked bank and card line, accrual and prepaid journal entries validated and exported as an ERP import file (with no post function at all), an indirect-method cash flow statement, and the month's close package workbook for the outsourced accountants, checked by a style linter before a human sees it.

**The agent team spec**: a Lead plus four workers (Intake, Close, Treasury/AP, Checker) for the daily loop, with copy-paste prompts, a handoff contract and a 7-day launch plan.

## Architecture

```mermaid
flowchart TB
  REG[Registry<br/>flows, domains, metrics, capabilities] --> LINT[Registry lint in CI]
  REG --> TRIG[Trigger dispatcher<br/>cron / cadence / state / event / manual]
  GATE[Enabled-flows allowlist] --> TRIG
  TRIG --> RUN[Single run path]
  RUN --> ACCESS[Access layer<br/>channel -> domains -> tool allowlist<br/>minus never / hard_stop]
  ACCESS --> AGENT[Claude agent<br/>PreToolUse hook re-checks every call]
  AGENT --> CONN[Scoped connectors<br/>ERP, card platform, BI, Drive, mail, chat]
  RUN --> CHECKS[Checks<br/>passed / failed / unimplemented]
  RUN --> STORE[(Postgres store<br/>runs, findings, overrides)]
  RUN --> AUDIT[(Hash-chained audit log)]
  EVID[Evidence probes<br/>ask the artifact] --> STORE
  STORE --> DIGEST[Daily digest + index]
  AUDIT --> DIGEST
  DIGEST --> HB[Heartbeat ping on successful send]
```

The registry declares intent; the store records fact. When they disagree, the index shows both rather than letting either win. Every trigger goes through one run path, so access scoping, audit and check recording cannot be skipped by a new kind of trigger.

The agent team sits on top: workers write proposals to dated handoff files, the Checker passes or fails each one, and only the Lead applies changes to the task tracker and assembles the morning brief.

## Engineering decisions worth noting

- **Liveness is evidenced, never self-reported** → a callback is exactly as available as the thing it reports on. In the failure that matters (nobody ran the job) nothing calls back and nothing complains. So every entry the Controller does not run itself declares a probe against the artifact it should have produced, and the digest's MISSED section is computed from the cadence, not from a list of errors.
- **Boundaries enforced in code, prompt last** → four layers, in order: the tool surface is computed per channel and per entry, with forbidden capabilities subtracted before the run; department-scoped connectors are bound server-side so no argument can widen them; a pre-tool-use hook re-checks every call; then the prompt. Outbound chat sends are withheld from every agent run, and the conversational path was removed rather than disabled.
- **A check has three outcomes, not two** → `unimplemented` never passes, because a declared check that passes silently reports coverage that does not exist. It also never blocks, because a check that halts the close before anyone writes it gets deleted instead of written. A reconciliation check with no stated tolerance fails lint.
- **A designed way out of a wrong check** → overriding a blocking check needs a reason, a named human and an expiry (capped by a database constraint). It appears in the digest every day it is live, and three overrides of the same check in a quarter open a finding automatically.
- **Tamper-evident audit with an outside anchor** → each event carries the previous event's hash; appends take an advisory lock and a unique constraint backs it up; the app's database role can only insert and select. The chain head is posted daily to a place the process cannot edit, which is what turns tamper detection into something checkable.
- **Code calculates, Claude assembles, a person signs** → nothing in the close layer calls a model. Every number can be rerun and diffed, and anything needing judgment comes out as a question, never a guess. The switch-on metric is concrete: the outsourced accountants make zero changes to the proposed entries for two closes running before their scope is reduced.
- **One writer per shared system** → in the agent team, only the Lead writes to the task tracker, behind a lock file with a staleness window. Workers propose; the Checker can only say PASS or FAIL with the exact line and rule; a second FAIL goes to the Lead as Blocked. A source that returns zero items is Blocked, not "nothing new", because an expired connector looks exactly like a quiet night.
- **Loud failure over quiet zeros** → the weekly gas report raises on a bad credential for its primary window instead of posting a report that says zero was spent; a period-label mismatch that made the close review compare two empty months now returns a question instead of a pass; a dead-man's heartbeat fires only on a successful send, so a digest that never arrives is an alert, not a quiet day.

Scheduling traps found and fixed along the way: the scheduler library indexes weekdays from Monday (so `5` meant Saturday), prebuilt cron triggers ignored the scheduler's time zone and ran in UTC, and the ERP's query API returns aggregates as strings. Each had already caused a silent failure; each now has a test.

## Outcome

- The Controller runs 24/7 on a hosted worker, independent of any laptop, with flows gated by an explicit enabled-flows allowlist. It has about 190 tests, including Postgres-backed store tests.
- The registry, index and digest give one screen that answers what should run, what did, and what was missed.
- The close preparation layer is complete and tested against synthetic fixtures, runnable by hand today, and switched off until it proves itself against a real close.
- The launch plan puts consolidating the overlapping jobs first. The spec's first target, the morning run, is worth an estimated 20 or more hours a month.
- The spec was revised once it met the code: version one proposed freezing the Controller and building beside it; version two builds the team on the Controller instead.

## Related: OTC reconciliation and venue live-fire testing

Two smaller projects feed the same finance picture.

- **OTC reconciliation.** A service that syncs fiat movements from the operating bank and stablecoin activity from a stablecoin issuer (one client per legal entity, plus a second issuer added later) into a reconciliation workbook. The ledger invariant: every balance change has a movement row, and a conversion writes both an activity row and two movement legs. Opening balances for crypto are left blank on purpose. The issuer's API replays from inception and sums exactly to live balances, so a typed opening balance would be an assertion nobody can verify. A daily verification job reports zero missing rows and zero unidentified addresses, so drift surfaces on its own. Syncs are idempotent upserts.
- **Venue live-fire testing.** A durable-workflow harness that runs small, capped round trips (deposit, convert, withdraw) against stablecoin venues on a schedule, across chains, and writes per-step telemetry: latency, received amount and the haircut derived from it. Fees are measured as sent minus received rather than trusted from the venue's payload, which catches undocumented costs. Cycles are correlated by a sub-cent nonce in the amount, because one venue's API has no reference field. Each venue path has its own kill switch. The analysis notes that gas dominates cost at small notionals, so venues are compared only at matched notional.

## Stack

Python 3, Claude Agent SDK, Slack Bolt (Socket Mode), APScheduler, Postgres, pytest, Railway. openpyxl for workbooks. The related projects use TypeScript, Next.js and durable workflows on Vercel, viem for chain interaction, and Google Sheets with Apps Script as the workbook layer.
