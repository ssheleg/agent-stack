## v0.33.6 (2026-12-04): system documentation in English (order 72185b98)

- **The living system documents are English.** Order 72185b98 (owner, 2026-11-27): architecture and system
  documentation is written in English; owner quotes stay inside «» or a `>` blockquote, and a Russian trigger
  phrase a user types stays as quoted data. The translation landed on `main` in the English-docs PR of
  2026-12-03; this release carries it. fabric-workspace's scan counted 23 living Russian system lines here on
  2026-12-03; `python3 tools/lang/cyrillic_scan.py check .` now exits 0.
- **New Russian lines fail the gate.** The scanner copy (`tools/lang/cyrillic_scan.py`, its source hash in
  `tools/lang/SOURCE`), `.cyrillic-allow` with a reason per glob, the `.githooks/pre-commit` hook and a step in
  the nightly `validate` workflow.

## v0.33.5: the X link opens the profile, not the follow dialog

- **README's link to @sshlg93 is the profile itself.** It pointed at `x.com/intent/follow`, which
  opens X's follow dialog instead of the profile; it now points at https://x.com/sshlg93, with the
  visible text unchanged. Owner order of 2026-12-02, relayed by the Fabric CEO. Nothing else changes.

## v0.33.4: agent-harness advertises the prompt-and-tool audit, not the bare «аудит агента»

Board row B-162 (family audit of 2026-11-11, finding A3), after the hub routed the new phrases
(sshlg-skills 1.89.0, PR #308).

- **The description's trigger is now «аудит промпта и инструментов агента».** The bare «аудит
  агента» also names `fabric-agents:assessing-agents`, a whole-agent assessment against the
  private agents database, so a listing that offered it here sent that job to the wrong skill.
  «аудит системного промпта агента» joins the body's `## Triggers`.
- **Boundaries gain a paragraph against `fabric-agents:assessing-agents`** that says which of
  the two jobs a bare «аудит агента» means. The hub's route still lists that phrase for this
  skill; this paragraph keeps the hook's forward check true until the hub retires it.
- **Two trigger cases:** q13 (positive, the new phrase) and q14 (near miss, an agents-database
  assessment). Not run against a model: trigger evals are re-run only on a decision to.

## v0.33.3: the ledger guard, and what the Fabric contract accepts

- **`test/audit_regressions/ledger-names-shipped-version.py`**: the first release candidate in
  `docs/evidence/verification.md` must equal `package.json`'s version. v0.33.0 shipped without
  its row and the hub's member-ledger ratchet refused the pin, which cost v0.33.1; the refusal
  now happens in this gate, before the tag.
- **agent-interop `mcp-two-doors.md`**: fabric-agent-contract `v0.1.0+2026-11-19` (DEC-0182)
  checks a capability missing from a compact `tools/list` against the same-named `search`
  operation, so FAC-SEM-017 no longer forces old names back into the list; folding
  `fabric.job.*` into `execute` is the contract's row CT-345; the service kit's
  `serve_compact(domain)` (fabric-agent-adapter 0.98.0). Spec pin and read date updated.

## v0.33.2: old tool names stay callable; the `Mcp-Name` trap

- **agent-interop `mcp-two-doors.md`**, "Moving an existing server": an old tool name leaves
  `tools/list` in the same release, recorded `retired` with its date, and stays callable through
  `tools/call` as a deprecated alias; it is no longer removed after one release. The agents
  database decided this under its R28 (shipped names are only added), board thread 1c1524e4,
  2026-11-18. Rule one in SKILL.md and the conformance checklist follow.
- **A new trap**: `execute` forwarding its own `Mcp-Name: execute` header to the operation's
  handler is refused 400 by an MCP `2026-07-28` transport check; test the doors over HTTP with
  real headers (seo-content-agent TRAP-587).
- `docs/evidence/verification.md` heads with v0.33.2 in the same release, so the hub can pin it.

## v0.33.1: the verification ledger names the shipped version

- `docs/evidence/verification.md` gains the v0.33.1 candidate, which carries v0.33.0's two-door
  doctrine; the sshlg-skills validator refuses to pin a member whose ledger describes an older
  version than it ships. No skill changes.

## v0.33.0: every MCP server we build has two doors, `search` and `execute`

The operator's rule of 2026-11-18 (fabric-agents-database session b590fc74): an MCP server we
build or run lists only `search` and `execute`, best practice for every MCP design, data rooms
first.

- **agent-interop `references/mcp-two-doors.md`** (new): the rule and its scope; why (context,
  selection, one gated path, a stable surface); the `search` catalogue (operation name,
  `purpose`, `inputSchema`, `effect`, `gate`, `example`, deprecation; paged, ranked, filtered
  by the caller's scope); `execute` (one path through the interface's gate, idempotency key
  for effects, typed refusals `unknown-operation`, `invalid-arguments`,
  `idempotency-required`, `idempotency-conflict`, AN-7 gates; not a shell or code mode); at
  most three direct tools, each with a recorded measurement, protocol-required tools such as
  the Fabric kit's `fabric.job.get` counted among them; moving an existing server (inventory,
  both doors, one release of aliases for the old names, callers moved); the contract
  snapshot (the whole catalogue); conformance tests; traps.
- **agent-interop SKILL.md** gains "Rule one" with the rule in short, a dispatch row and the
  index row.
- **agent-surface.md**: AN-3's capability owes an operation in the catalogue; the MCP snapshot
  of a two-door server includes the whole `search` catalogue. Its `tools.md` citations moved
  by five lines with the new paragraph there (anchors in
  `test/audit_regressions/ai-native-agent-surface.py` updated).
- **agent-harness `references/tools.md`**: "Fewer tools than you think" points at the two
  doors; its advice now applies to each operation.
- **mcp.md**: the tools paragraph points at the rule (same line, no citation moved).
- **`test/audit_regressions/mcp-two-doors.py`** holds the contract parts, the pointers and
  the no-em-dash rule.

## v0.32.1: the host's model map, a pinned interop revision, fresh source dates

Family audit of 2026-11-11 (findings A1, A2, A4, A5; A3 filed as board row B-162).

- **The host's model map and per-agent budget default** (closes Fabric board request
  f7155442). `agent-orchestrator/references/llm-proxy-billing.md` gains a subsection: before
  choosing a model or a budget for an agent, read the host's recorded model map and per-agent
  spend default (for example a wiki page such as `synthesis/llm-models.md`), route user content
  per that map, respect the provider refusals it records, set the key limit and the in-code
  monthly stop just under the recorded default, and when the host records none, say so and pick
  conservatively. agent-harness replaces "Not covered: model choice" with the same rule in
  short; agent-orchestrator §6 points to it and its checklist gains one line. The orchestrator
  body paid by dropping §1's duplicate of the three-level model precedence (body 4670 to 4719
  of 4750 tokens, cl100k); agent-harness 3055 to 3183.
- **agent-interop declares its revision in `compatibility`**, as its own checklist asks: MCP
  `2026-07-28` and A2A v1.0 (spec 1.0.0, release v1.0.1), both checked live 2026-11-11.
- **Source dates re-read 2026-11-11.** MCP still serves `2026-07-28`. A2A: spec 1.0.0 unchanged;
  it joined the Agentic AI Foundation (under the Linux Foundation) on 2026-08-27. MCP Registry:
  schema `2025-12-11` still the newest released, still preview under the v0.1 freeze; an
  unreleased breaking change (one remote URL shared by several server names) is noted.
  agentgateway: pin moved from 1.4.x to 1.7.x, with the 1.5 and 1.7 breaking changes that touch
  this file (JWT `iss`/`aud`, encrypted MCP sessions, tool-output guards, no loopback for dynamic
  backends) and the current top-level config keys.
- **`test/evals/RESULTS.md`** carries a dated note: the last trigger run measured 0.17.1's
  descriptions, which have all changed since. Not re-run.

## v0.32.0: a product's agent surface, and proving agents can use it

- **agent-interop `references/agent-surface.md`** (sshlg-skills plan `2026-11-09-ai-native`,
  packet P-AS): the canon index AN-1 to AN-10 with each rule's home and raw URL; AN-3 one
  contract for the UI and the agents, with its mechanical proxy and the `internal: <reason>`
  marker; the schema-first contract source, the generated snapshot (MCP `tools/list`, OpenAPI,
  `--help --json`) and the diff classes `none`, `additive`, `breaking`; AN-7 the gate protocol
  (typed refusal naming the gate, `human_steps` with URL and action digest, MCP `2026-07-28`
  `input_required` for values the caller can supply, `confirm: true` is not approval); AN-8 a
  safe surface (OAuth 2.1 / MCP authorization with per-client consent and Client ID Metadata
  Documents, the `iss` check, Fabric T0/T1/T2 as one binding, principal ceiling, effect
  classes, idempotency keys, dry-run, audit row pseudonymised on erasure, untrusted marking,
  limits naming their window, deprecation with sunset instead of renaming); outbound events and
  webhooks; discovery (`AGENTS.md`, a proving call run with a real client); a CLI readiness
  checklist; profiles `public`, `internal`, `library`; notes for feature flags, LLM features,
  offline sync, SSO consent.
- **agent-evals `references/operability.md`** (AN-9): the proving call and per-capability
  contract tests as the deterministic gate; the cold-agent run as judgment (one task per
  agent-channel scenario of a `must` story, panel personas, `pass^k` with k = 3, sandbox gate
  fixtures, state-change asserts, authorization before effect, transcripts as fixtures, spend
  cited); the eight per-step checks task-pipeline's agent-tester reports.
- **agent-interop owns the wire and a product's surface; agent-harness owns tool shape.** The
  description said tool design was agent-harness's while the body said it was not covered and
  sent readers to another plugin; both now name `agent-harness/references/tools.md`, and
  `mcp-ship.md` agrees. Description 283 → 281 characters (whitespace collapsed); it now names
  a product's agent surface.
- Triggers: agent-interop "agent surface", "агентная поверхность", "AI-native", "API для
  агентов" ("шлюз для агентов" moved from the description to the body). Four, because the
  hub routes a member's new words ahead of its release under a cap of four `PENDING` words.
- agent-evals body 4742 → 4734 tokens (cl100k): two rows and a closing paragraph shortened to
  pay for the new reference row.
- Outcome cases written before the prose: `AI-OUT-006` to `AI-OUT-008` (billing exposed to
  agents, a gated refund, a CLI made agent-ready) and `AE-OUT-006` (operability); each failed
  on the installed 0.31.4 baseline (`test/evals/RESULTS.md`). `test/audit_regressions/ai-native-agent-surface.py`
  holds the canon index, the citations (each `file:line` resolves and the load-bearing ones
  still hold their text), the description budget and the cases.

## v0.31.4: descriptions name their subject first

- **agent-interop and agent-harness name their subject within the first 57 characters** (hub
  board row B-285; Hermes shows only that many). agent-interop was "Use when an agent talks to
  anything outside its process: MCP server or client, A2A " and is now "Use when an agent speaks
  MCP, A2A or a gateway beyond its"; agent-harness was "Use when the question is what the agent
  is told, not how its loop is wired: system" and is now "Use when deciding an agent's system
  prompt and tools, not". Lengths 283 and 296; the quoted triggers and the Not-for boundaries are
  unchanged.

## v0.31.3: descriptions within a 300-character budget

- Every skill description now fits a budget of about 300 characters (hub board row B-255 (a)):
  Claude Code lists every installed skill's description each session against a shared budget of
  about 30,000 characters, and the operator's listing measured 51,178, so less-used skills lost
  their descriptions. Measured with whitespace collapsed: `agent-evals` 422 → 294, `agent-harness`
  445 → 291, `agent-interop` 368 → 299, `agent-orchestrator` 458 → 299; total 1693 → 1183.
- Each description keeps its router sentence, its boundary against sibling skills, the opt-out
  phrase and a short English and Russian trigger list. Every quoted trigger the description
  dropped is kept in the body's `## Triggers` section, so the family hook's words stay advertised
  (`test/advertised_check.js` in the hub).

## v0.31.2: the member gate declares its divergence too

- `test/family_gate.py` adds `# diverges: none` under `# shared-mechanism: family-gate`; the hub's
  cross-repository check requires both lines. No behaviour change.

## v0.31.1: the member gate declares its shared mechanism

- `test/family_gate.py` opens with `# shared-mechanism: family-gate`, as the hub's
  cross-repository check requires of every copy of a shared mechanism. No behaviour change.

## v0.31.0: a support quality standard for agents that answer people

- `test/family_gate.py`, the family's canonical member gate (hub B-108, B-109): the board
  parses (every row as wide as its header, no id twice) and `release.yml` keeps the tag-ancestry
  check (`fetch-depth: 0`, `git merge-base --is-ancestor`), each watched failing on a plant by
  `--self-test`. Wired into the gate; a byte-for-byte copy of the hub's `member-gate/family_gate.py`.
- **agent-evals `references/support-quality.md`: the support quality standard v1** for agents
  that answer people (issue #56). The per-turn record (A1); four metric families per channel
  per closed UTC day, a metric not computed is "not measured", never 0 (A2); first-reply p90
  targets per channel kind: private chat under 30 s, mail under 4 h, store reviews under 24 h,
  group chats within the agent's come-back window; first reply measured from the person's
  message to the sent reply; rubric v1 and why factual accuracy is not the judge's job (A3);
  the judge, from another vendor, alerting on a check only after 80% human agreement (A4);
  `support.quality_daily`, counts and codes only (A5); autonomy without blocking (A6);
  portability (A7). Plus the weekly assessment loop (findings with cause class, owner,
  action and priority, compared by finding id), the checks that caught real defects, and
  one deployment's baseline labelled as a measurement, not a target. Routed from the
  agent-evals references table and an agent-orchestrator checklist line.
- **`test/validate.py`: `check_support_standard_keeps_its_parts`** (four self-tests) fails
  when the standard loses a part heading A1 to A7, a channel kind's target row, or the
  "never 0" rule in A2 or A5.
- README: the reference count reads 32 (it read 27 while 31 shipped; `agent-harness` 10,
  not 7).

## v0.30.2: the ledger records the shipped version

- The verification ledger records this version: 0.30.1 shipped with the ledger still headed by the version before it. No skill changes.

## v0.30.1: no citations into a private repository

- `agent-interop/references/gateway.md` cited files and a commit inside a private repository of the operator's workspace. The citations now name the record without its private path. The trust tiers, money limits and human gates are unchanged.

## 0.30.0: short descriptions, triggers in the body

- **Every skill description is a router of 368 to 458 characters** (was 929 to
  939; total 3,742 to 1,693). The operator's Claude Code skill listing measured
  29,995 of about 30,000 characters for 134 skills, and 81 skills showed no
  description; a plugin skill cannot be hidden, so length is the only lever. Each
  description is one "Use when" sentence, four or five English and Russian
  triggers, and a "Not for" boundary naming the sibling; `agent-orchestrator`
  carries the refusal phrase. `Triggers:` takes a colon inside the folded scalar.
- **Every removed trigger phrase moved verbatim** into a `## Triggers` section of
  its SKILL.md body (8, 5, 11 and 9 phrases).
- **`agent-orchestrator` keeps its scope list in the body.** The description's
  "Covers" list (the saga across database and provider API among it) was the only
  place the body named that scope, and `fix-as-01.01` reads it; it now sits under
  `## Triggers`.
- **`test/validate.py`:** the member ratchet moves from 940 to the family soft cap
  of 500, and a description without a "Not for" boundary fails.
  The CI ratchet plant moves with it (500 passes, 501 fails on the ratchet), and
  the over-long plant pads past 1024 again.

## 0.29.0: incident checklist, solvable eval tasks, a prohibited-effect seed case

- **agent-orchestrator `references/governance.md` gains an incident checklist.** Six
  published incidents, each with its primary source (read 2026-10-19) and the control
  this pack draws from it: egress closed at the DNS resolver with an alert that stops
  the run; secrets split into pieces to evade scanners and uploads to public file
  hosts; compaction summaries that carried instructions the brief never gave; agents
  submitting third-party forms and working around tool limits; found credentials and
  a found wallet used without permission; Docker daemons exposed on port 2375 with LLM
  provider keys as the attacker's first target.
- **agent-evals §6: every task is shown solvable before it scores an agent.** A
  reference solution that passes all graders, a 0% pass rate across many trials read
  as a broken task, and a task with no passing reference reported as `TEST_ERROR`.
  Sources: Anthropic's eval guide and METR's investigation, where an estimated 30-40%
  impossible targets drove agents to cheat the scorer. New checklist line.
- **agent-evals `references/multi-agent.md`: "Goal met through a prohibited effect"**
  seed case, with the published precedent of agents invoicing strangers and mass
  emailing while chasing a revenue goal.
- **`test/validate.py`: `check_sourced_safety_rows_keep_their_sources`** (with four
  self-tests) fails when an incident row loses its id, row or https source, when the
  section loses its read date, or when the solvability rule or the seed case loses
  its source. Watched failing with three problems before the doctrine landed.

## 0.28.2 — bounded restart admission

- Resume only an owned stopped worker through the host's supported operation.
  A quiet stream does not prove a stall; one failed lane does not authorize
  stopping siblings or duplicating their in-flight work.
- Reconcile uncertain outward effects before replay. Run IDs and unchanged
  arguments do not guarantee cached completion or preserved context.
- Record finite attempt and deadline bounds, including host retries, and retain
  provider Retry-After/reset timing. Recheck task authority and ownership before
  each attempt; preserve the best partial when the series ends.
- Keep independent work moving while a watcher handles the eligible retry.
  Billing, sign-in, consent and secret-entry gates remain human; no account/key
  switching or cap bypass. Focused text controls cover known unsafe instructions,
  without claiming observed model or scheduler behavior.

## 0.28.1 — a limit stop is not a wait

There is no 0.28.0 package. The tag `v0.28.0` was pushed by mistake onto `cb8f699` (the 0.27.1
source) before this change merged. Its release run (38332687325) was cancelled before the
release and publish jobs ran, so nothing was published under that version. The tag ruleset
does not allow deleting the tag, so it stays.

- **agent-orchestrator §4 and `references/runtime.md` → *A limit stop is not a wait*.** A worker
  is a workflow lane, a sub-agent or a session. When it stops on a provider usage or session
  limit ("resets 5am"), it is restarted at once from where it stopped and is never left until
  the stated reset. The same holds when it fails on a rate-limit error after the host's own
  retries, or goes silent for 15–20 minutes with its task unfinished and no command of its own
  running. How each worker is restarted:
  - a lane is resumed with the same run id and the same arguments, and finished agents replay
    from the cache;
  - a sub-agent gets `resume` at its id;
  - a session is re-prompted.

  A second immediate stop backs off 2, 5, 10, then every 15 minutes while other work goes on.
  Spend, credit and billing limits are a person's gate: they are reported once and never looped.
  Every restart is logged.

  The reset time in a limit message describes one account at the moment of refusal. An account
  rotator or a short rate window usually makes it stale within minutes. A team running parallel
  workflow lanes observed this: six stopped on stated resets hours or days away, and each ran
  when restarted minutes later.

  The references index row for `runtime.md` names the usage-limit stop.

## 0.27.2 — owner board and release ancestry checks

- The repository validator now rejects missing boards, shifted rows, duplicate IDs
  and declarations hidden outside the primary table. Grouped AG IDs and the
  explicitly separate three-column reference summaries retain their own meaning.
- Release validation now requires a full-history checkout and an unconditional
  ancestry refusal; conditional, ignored and unreachable guards fail validation.
- Sixteen process controls exercise the real validator. The first eight reproduced
  failures on the former gate; independent review found and closed an orphan-row
  bypass. AG-06b's command pipe is correctly escaped without changing its meaning.
- Full hosted checks run nightly or on a deliberately promoted frozen candidate,
  plus callable release validation. Ordinary pushes and PR edits do not trigger
  another full suite. No skill body, routing description or runtime hook changes.

## 0.27.1 — the temp-tree check reads the whole repository, and the old leak can be reaped by content

Closes board rows B-158, AG-06a and AG-06b (sshlg-skills plan R28).

- **Any receiver, and a renamed from-import (B-158).** `check_temp_trees_go_through_the_residue_ledger`
  matched `tempfile.` as the only receiver, so `import tempfile as tf; tf.mkdtemp()` and
  `from tempfile import mkdtemp as m` passed. The pattern is now make-skill 0.31.0's: a direct
  call through one receiver or none, and a one-line renaming from-import, are refused; two
  negative controls (alias, renamed import) were watched failing on the old pattern. Only
  whole-line `#` comments and `"""` blocks are skipped; chained receivers, function references,
  `getattr` and parenthesised multi-line imports are not seen. Line numbers are now the file's
  own, not the stripped source's.
- **Recursive, and beyond `test/` (AG-06a).** The check read `test/*.py`; it now reads every
  `*.py` the repository ships or runs (`test/` recursively, `plugins/`, `bin/`), skipping only
  `.git`, `node_modules`, `__pycache__` and `fixtures`. Its first run found a real bypass,
  `test/audit_regressions/instruction_budget.py:21` (`tempfile.TemporaryDirectory(`), now a
  `residue.workspace()` (the audit run reports `14 temp tree(s) created, 14 removed`).
  Exemptions are exact paths with a reason and a pinned count of makers: `test/residue.py`
  (1, the ledger itself) and `agent-harness/scripts/audit_agent.py` (2, a shipped tool's
  context-managed self-test that cannot import the suite's ledger). A third maker in an
  exempt file is refused, and an exemption for a file that no longer exists fails. A shipped
  script is told its own remedy. New CI negative self-test: an aliased maker in a plugin
  script, refused by file and line.
- **`python3 test/residue.py --reap-own` (AG-06b).** The trees the old `plant_guard_test.py`
  leaked are identifiable by content, so they can be reaped without claiming anybody else's
  directory: `test/reap_own.py` claims a direct child of the temp root only when it is named as
  `mkdtemp()` names, is not a symlink, holds exactly `copy/` (one of the fixture's five end-state file sets,
  byte for byte, regular files only) and optionally the fixture's own manifest, and has not
  changed for 24 hours (`--min-age-hours`). Dry run by default; `--apply` re-checks each tree
  before removing it. `test/reap_own_test.py` (6 cases, in `npm test`) runs in a sandbox
  temp root and plants near-misses by one byte, entry, name, symlink and manifest. Run
  against this machine's real `$TMPDIR` on 2026-10-12, dry: `0 tree(s) match` — the 2592
  trees counted on 2026-08-20 are already gone (`find … -path '*/copy/sub/b.sh' | wc -l` → 0),
  and both suites that leaked them now use `residue.workspace()`.
- **Review round on the first cut (blind reading of PR #45).** Seven fixes, each case written
  first and watched failing:
  - the reaper refuses a temp root that is empty, `/`, `$HOME` or an ancestor of `$HOME`,
    compared after `realpath` (exit 2, `CANNOT RUN`); `--tmpdir /` and `--tmpdir $HOME` were
    accepted;
  - `--min-age-hours` refuses non-finite values and anything under 1 h, and a non-numeric
    value is `CANNOT RUN` instead of a traceback;
  - `--apply` renames each tree atomically to a quarantine name in the same root, re-verifies
    the renamed tree, and only then removes it; a tree changed in that window goes back to
    its own name;
  - the fingerprint includes the directory set (`copy/sub`, plus `copy/.git` for the churn
    state), so an extra empty directory makes a tree somebody else's;
  - the counts are the fixture's: eight cases end in five distinct file sets. The first cut
    said seven and carried a sixth set (`.git/index` = `before`) the fixture never ends in;
  - an exempt shipped file is held to the `with … TemporaryDirectory(` form line by line: a
    bare `mkdtemp()` swapped in for one of `audit_agent.py`'s two context managers kept the
    count at 2 and passed;
  - stated as a limit, not fixed: a string literal containing `"""` pairs with the next one in
    the file and hides every maker between them from the check.

## 0.27.0 — trust by machine, Fabric jobs, and room in every description

Integration wave 4 of the family's waves run (sshlg-skills plan R23–R26). The first cut
(`4f88a0e`) failed three blind readings; this entry describes what ships after the fix round.

**Final polish after the second reading** (unit and seam pass, product pass with risks):
the approval-document paragraph is scoped to T2 (a T0/T1 caller presents no `approval/1`);
the T0 row no longer lists the descriptor token as what places a caller — it is the host's
own credential (DL-12); the T1 row names the undecided proposal to scope T1 in
`authority.md`; `mcp.md` names all three per-reply keys (`degraded`, `human_steps`,
`sources`) while still not teaching them as a contract (B-156); the agent-interop trigger is
"токен делегирования", not "делегирование", so sub-agent delegation stays with
agent-orchestrator (939 chars); AG-06a/b name plan R28 as deferred; B-157 records that the
adapter's back-links run one way.

- **Delegation starts with whether a caller needs a token (R23).** The delegation section of
  `agent-interop/references/gateway.md` now opens with the trust tiers, each sentence citing
  the contract rule it restates:
  - T0 is the operator's own machine, T1 an enrolled machine of the same owner, and T2
    everyone else (DL-25). T1 enrolment is Fabric's roadmap item RM-21, still open, so no
    machine is T1 yet.
  - A tier belongs to the caller's origin, not its connection: a call relayed onto loopback
    is T2 unless the relay proves the origin (DL-25).
  - A callee must not require a token, an approval or a grant record from a T0 or T1
    caller, even when it serves T2 callers too (DL-26). A token such a caller presents is
    verified, refused when invalid, and used for attribution and narrowing.
  - Every tier keeps the money limits (L0, the project's limit, each key's ceiling) and all
    five human gates: sign-in, consent, payment, top-up, a secret typed into a hidden
    prompt.
  - A token-less T0 call is metered by Observatory's defaults: `slotsRequireGrant:
    when-token`, keyserver delegation `off` (`METER.md` M0).
  - The paragraphs older than the tiers are scoped to match the amended contract: failing
    closed with no issuer applies to T2 callers (DL-8), and retiring the descriptor token
    applies across the machine boundary (DL-12).
  - The delegation pin moves from `8e49fbd` to `3cb03ab`, which carries DL-25 and DL-26.
    The rationale sentences that had no source are gone. At the new pin the meter's onward
    token has an exact scope and effect `none` (not "read-only"), and a device approval
    no longer exists (DEC-0045), so both sentences now say that.
- **Fabric jobs as the worked fallback for MCP Tasks, and the well-known `degraded` list
  (R24).** `references/mcp.md`, pinned to fabric-agent-contract `bcada4a`:
  - names `output` and `scope` in the result envelope;
  - says how to answer an input request (`inputResponses`, §C3.3);
  - replaces "works unchanged" with what the contract says: a caller that does not
    negotiate Tasks keeps receiving the job handle, and its states are the Task states;
  - teaches the service's well-known `degraded` list as `service.md` defines it: always
    present, empty means full health, `setup: true` marks a setup state.

  The per-reply `degraded`/`human_steps` envelope has no contract home yet. It is named as
  an estate convention and deferred to backlog row B-156.
- **Pointers out, not copies (R25).** `agent-interop` names
  `fabric-agent-adapter:creating-fabric-agents`, `:adapting-projects-to-fabric` and
  `:building-fabric-services`, and `observatory-log:handling-secrets`, each fully qualified.
  A new named check in `test/validate.py` (`check_interop_points_to_the_estate_skills`)
  fails when any of the four is missing.
- **Every description keeps 30 characters of room, and the gate holds it (R26).**
  `test/validate.py` ratchets descriptions at 940 characters (house limit 970 unchanged).
  Measured: evals 929, harness 936, interop 937, orchestrator 938.
  - `agent-evals` names "observability" again.
  - `agent-interop` adds "delegation token", "on behalf of" and «делегирование»; all 46 of
    the hub's agent-stack triggers are still substrings of their descriptions.
- **Watched failing:** a 941-character description (940 passes), a removed
  `building-fabric-services` pointer, and the first cut's `gateway.md` and `mcp.md` against
  the new `test/audit_regressions/w4-fabric-doctrine.py` (5 of 5 cases fail). The first two
  run as negative self-tests in CI.
- **A CI plant that had stopped planting.** "A description must stay inside the working
  limit" prepended a fixed 53 characters, which reached 970 only while agent-evals sat above
  917. At 911, in the first cut, it planted nothing and failed run 38204211436. It now sets
  an exact length of 971 and requires the working-limit message.
- R28 (residue rows AG-06a/b) is not in this release and stays on the board.

## 0.26.0 — delegation: which agent acts, for which person

- **`agent-interop/references/gateway.md` gains the on-behalf-of model (B-155).** The file
  already said that authority does not travel down a chain of agents by itself, but not how it
  should. The new section describes it:
  - a short token in RFC 8693 shape: `sub` is the person, the nested `act` chain lists the
    agents, `aud` names exactly one callee, then `scope`, an effect ceiling and a grant reference;
  - one issuer that only narrows on each onward hop;
  - the callee checks the token offline against a published key set, in a fixed order;
  - calls go direct, with no proxy, and a forwarded call carries the token in a header of its own;
  - a service's own token is never used to call it;
  - spend is checked with a separate meter token, and `limit-reached` names its window;
  - an approval is a document signed over an RFC 8785 action digest and is used once;
  - one set of refusal codes;
  - what this model does not protect against.
- Fabric `fabric-delegation/0.1` is the worked example (DEC-0039 at
  `passioncode-ai/fabric-agent-contract@8e49fbd`, ADR-0144 at `passioncode-ai/fabric@812876cf`),
  pinned on its own "Delegation pinned" line. Three traps are added: calling a service with its
  own token, `aud` as an array or a token with no `typ`, and trusting the token's spend claim.
  `agent-interop`'s reference table names delegation as a reason to load the file.

## 0.25.6 — a lightweight tag cannot publish a release

- **The release refuses a lightweight tag.** `release.yml` gains one step, right after
  checkout and before any gate: `git cat-file -t` on the tag must print `tag`; a `commit`
  fails the job with the remedy (`git tag -a <tag> -m '<release>'` at the same commit)
  before anything is published. `git describe` and `git submodule status` see annotated
  tags only, and the 2026-10-09 family wave cut four lightweight member tags that the
  umbrella then read as each member's previous release. The step is identical across the
  family (umbrella plan 2026-10-10, T5 / REQ-6). Published tags are not re-cut.
- No skill, reference or installer change.

## 0.25.5 — admit current context and promote research deliberately

- Add on-demand guidance separating current pointers from dated archives, with
  scoped sources, owners, status, revisit conditions and explicit uncertainty.
- Preserve historical evidence and authority while returning compact retrieval
  packets; a copied summary or newer experiment does not establish current truth.
- Remove an unscoped benchmark headline and unsupported ranking of prompt gains
  from active guidance; retain scoped primary-source evidence in the task receipt.
- Replace unrelated legacy contributor instructions with actual native checks,
  skill owners and evidence/release boundaries; link the historical version.
- Add a bounded research-to-skill promotion procedure and manual counterexamples.
  No automatic memory edits, runtime changes or measured quality claims.

## 0.25.4 — measure instruction budgets before cleanup

- Add an on-demand agent-harness procedure for preserving requirements while
  reducing always-loaded instructions; eager imports do not reduce context cost.
- Add a read-only, explicit-input checker for character/byte counts, bounded
  imports, duplicates and incomplete graphs, with synthetic preservation tests.
- Keep host loading and model outcomes separate from file measurements. No global
  router, private configuration, authentication or third-party skill changes.

## 0.25.3 — evaluate the composed agent team

- Add an on-demand agent-evals reference for lost global constraints, correlated
  evidence, suppressed concerns, summary-borne authority and late branch results.
- Keep member-level results separate from team acceptance; compare topology changes
  with explicit budgets and preserve happy controls. Primary research is attributed
  with its experimental limits; the proposed rubric is not a measured improvement.
- No runtime, hooks, tools or dependency changes.

## 0.25.2 — the verification ledger follows the harness release

- Add the current harness requirements to `docs/evidence/verification.md` in
  the same commit as this release. The umbrella correctly refused 0.25.1 because
  the member ledger still named 0.24.3; the dedicated research handoff did not
  satisfy the canonical ledger contract.
- Keep the published 0.25.1 evidence and the unreleased 0.25.0 tag incident
  explicit. No runtime, reference behavior or dependency changes.

## 0.25.1 — workbench harness contracts, with a bounded ECC transfer

- Distinguish a kernel harness from the operating layer around an existing agent.
  The family is the latter; skills are components, not an OS security boundary.
- Add an on-demand `agent-harness` reference for install ownership and loaded
  state, bounded hooks and failure policy, evidence-bearing handoff, artifact-bound
  eval receipts, replay limits and scoped learning. Existing family owners remain
  authoritative; no duplicate runtime, schemas or receipt store is introduced.
- Attribute the selective ECC review to commit
  `2b6e839771e53096d8451a213d40dc64ec8acac0`; retain the adoption matrix,
  source digests, acceptance cases and explicit limits in the research ledger.
- Version 0.25.0 was not released: its protected tag was mistakenly created
  at the previous revision after GitHub rejected a merge method. The queued
  release was cancelled. Version 0.25.1 preserves the tag history and publishes
  the reviewed change from its actual merged commit.
- No new hook, network dependency, telemetry or service is installed. Structural
  checks are not represented as measured improvements in agent outcomes.

## 0.24.3 — the budget stops being estimated, and two skills stop naming a file they do not ship

Hygiene from the 2026-09-13 family audit (HK-11).

- **The body budget is MEASURED.** This gate divided by a calibrated 3.9 chars/token; the
  calibration drifted. Measured 2026-09-14 against the authority's tokenizer:
  `agent-evals` estimated **~4961** and measured **4374**; `agent-orchestrator` estimated
  **~4762** and measured **4309** — two files reported past the working limit with 300+
  tokens of real headroom. make-skill v0.28.0 closed the same defect in the family
  auditor by measuring. With no tokenizer installed the check now **discloses** rather
  than issuing a verdict from the wrong instrument.
- **`agent-harness` and `agent-interop` named `test/validate.py`** — a repository file
  that does not ship inside a skill, so it resolves at the repo root and nowhere an
  installed reader stands. Both say "this pack's repository validator" now.
- **`agent-harness` declares `compatibility`**: it ships `scripts/audit_agent.py`, and a
  skill that needs an interpreter says so in front matter.
- **`plugin.json`'s homepage** matches `package.json` and the forge
  (`skills.sshlg.me/skills/agent-stack/`) instead of the GitHub URL.
- **The README names what loads on demand** — 27 reference files, counted per skill from
  the tree, not stated — and both invocation forms (`/agent-stack:<skill>` and
  `/<skill>`), because which one resolves depends on how the pack was installed. The
  installer line said "both skills" over a pack of four.

## v0.24.2 — the ledger section names the version it ships

The previous patch wrote the ledger section BEFORE bumping the version, so the
section named the version that was being replaced and the lag it existed to
close survived it. Order matters here: bump, then write the section against what
is now declared.

Nothing else changed.

## v0.24.1 — the ledger catches up to the version it ships

A member's ledger is fixed in that member's own release. The umbrella's ratchet
counts members whose ledger describes a version older than they ship, and the
release wave of 2026-09-10 put this one on that list — its gate did not demand a
section, the umbrella does.

The v0.24.0 section is written now, naming what shipped and what
confirmed it.

## 0.24.0 — the agent stack closes its audit findings

Sherlock external-v3 (24 findings), each carrying its own executable regression
under `test/audit_regressions/`.

CI now MEASURES the token budget with a real tokenizer instead of estimating it
from character count — the pinned auditor had been issuing a token verdict from a
chars/3.9 estimate, which is the defect that script's own doctrine names.

## v0.23.2 — a path that resolves only from the neighbour's directory, and the description with no room left

Family audit 2026-09-06 (wave AUDIT-WAVE-0906) brought three findings for this member.
Two changed files; the third changed a board instead.

**Two references pointed at `references/kv-cache.md` from directories where it does not
exist.** `agent-evals/references/otel-genai.md:137` and
`agent-interop/references/mcp-scale.md:92` both named the bare path; the file lives only
in sibling `agent-orchestrator`. The prose around each named the sibling, so a reader
could recover the target — but the path as written resolves to nothing from either
skill's own root, and a bare `references/x.md` means *this skill's file* by the
validator's own rule (`test/validate.py:263-267`). The check never saw them because it
reads SKILL.md alone; these sat in reference files nothing scans. Both now read
`../agent-orchestrator/references/kv-cache.md`, which resolves from each skill's root —
and the leading `../` keeps the validator's lookbehind from reading it as a claim on a
local file.

**`agent-interop`'s description sat at exactly 970/970 — the working limit with zero
headroom** — so the next trigger, the next boundary clause, any edit at all would have
fought the gate before doing its work. Eleven characters of connective prose trimmed
("another agent" → "an agent"; two list-internal "and"s → commas): now **959/970**, with
every quoted trigger phrase untouched — **14 before, 14 after**, English and Russian,
counted by re-folding the YAML scalar rather than by eyeballing the diff.

**The audit also asked for a debulk of `agent-orchestrator` and `agent-evals`, and that
was declined rather than done blind.** Re-measured at this commit: **4655/4750** (98.0%)
and **4631/4750** (97.5%), both `0 GAP`. The family precedent (B-141 class) is that
manufacturing headroom with no pending edit is negative-value work: room bought today is
spent by nobody, and a trim chosen without the edit it serves cuts on the wrong line.
Filed as board row **B-135** — the debulk belongs to the release that next edits these
bodies, beside B-129's standing record that the durable remedy for `agent-orchestrator`
is a split, not a trim.

## v0.23.1 — the registry card stopped being ten releases stale

`SKILL-CARD.md` carries the fields Anthropic's Skills-for-enterprise guidance asks every
organisation to keep — *"written so somebody who did not build this can decide"*. It said
**`0.13.5`** while this package shipped **`0.23.0`**: ten minor releases of behaviour the
card does not describe, at the root of a public repository, in exactly the field that
dates it.

**Nothing read it, so it could only drift.** The version moves in `package.json`,
`plugin.json` and `marketplace.json` on every release; the card was in no list. Measured
2026-09-01 across the family: four of nine cards were behind, this one worst.

The check refuses a card whose `Version` row disagrees with `package.json`, and refuses a
card that states no version at all — one a reader cannot see go stale is worse than one
that lags visibly. Watched failing before it shipped.

**And one thing found on the way**: `test/validate.py` carried an invalid escape sequence
in a docstring — `\|` in a non-raw string — which Python already warns about and future
versions will reject. In a file that exists to refuse malformed rows, from a paragraph
explaining how to escape a pipe. Now raw; the file compiles with zero escape warnings.

## v0.23.0 — the wire format for §7, and the three things it will not carry

`agent-evals` §7 said *what* to instrument in four bullets and named no format.
`references/otel-genai.md` is the format — and the reason it is worth its own file is not
the field list but the three places the standard refuses to carry what this skill requires.

**Read the status before encoding any of it.** The conventions have moved out of the main
`semantic-conventions` repository into their own, whose README lists **Schema URL: `TODO`**,
and every document is `Status: Development`. On the inference span the only `Stable`
attributes are the ones borrowed from core semconv; **every `gen_ai.*` attribute is
Development**. Adopt it anyway — a moving standard beats a private vocabulary nobody else's
tooling reads — but pin the version and treat any branch on a `gen_ai.*` name as code with
an expiry date.

**The evaluation event has no field for who produced the score.** `gen_ai.evaluation.result`
carries a name, a value, a low-cardinality label and an explanation, and nothing about the
scorer — while §7 requires exactly that (`human` | `llm_judge` | `code_check`), because a
score with no source cannot be calibrated or audited. OpenInference has the field under
another name, `annotation.annotator_kind`, with our three values. The reference says to carry
it as a documented extension rather than drop the requirement: a judge score and a human
label that are indistinguishable on the wire get averaged by somebody downstream, which is
what §5's calibration exists to prevent.

**There is no cost attribute at all**, and usage is eleven numbers rather than one —
`input_tokens`, `output_tokens`, `reasoning.output_tokens`, `cache_read.input_tokens`,
`cache_write.input_tokens`, plus per-modality splits. **A cost from `input + output` alone is
wrong in both directions**: it bills cache reads at full price and misses reasoning tokens
and cache writes entirely. `gen_ai.client.token.usage` carries a hard **MUST NOT report**
when counts are unobtainable — absence over a fabricated zero, the rule `audit.md` already
states for attribution.

**And two seams that decide a design rather than a field.** The content-upload hook *"SHOULD
operate independently of the opt-in flags"* and *"SHOULD be invoked regardless of the span
sampling decision"* — so it is the last scrubbing point and it fires on spans nobody will
read; a masking hook meanwhile **cannot change the span name**, which is built from tool and
MCP target names, so redaction and naming are one decision. Verified against a shipping
implementation rather than assumed: OpenLLMetry's `is_content_tracing_enabled()` returns
**true when its environment variable is unset**, the opposite of the spec's default, so
prompts are captured unless you turn them off (`traceloop-sdk/traceloop/sdk/config/__init__.py`,
read 2026-08-31).

**Finally, two words that mean three things each.** *"OpenTelemetry-based"* answers a
transport question and no semantic one: Phoenix emits OpenInference, OpenLLMetry emits
`gen_ai.*` plus `traceloop.*`, neither is a subset of the other, and a trace assembled from
both is two disconnected halves under one trace id. And *"replay"* is durable execution
(recorded results, nothing re-runs), a trace playground (the call re-runs against the live
provider), or this skill's fixture replay (an assertion over a stored run) — `audit.md` asks
whether a run can be replayed without saying which, and the reference names the three.

## v0.22.0 — the failures named from outside, and the control that is absence

**`graph-engineering.md` was argued entirely from what breaks, with no citation behind it.**
*Why Do Multi-Agent LLM Systems Fail?* (2025) measured the same ground: traces from seven
mainstream frameworks — MetaGPT, ChatDev, AG2, Magentic-One — with human annotators
independently analysing ~**150 traces** at **Cohen's kappa = 0.88**, yielding **14 failure
modes in three groups**.

The reason to carry it is that the three groups land on this file's own five-field node
contract without being bent to fit: *system design flaws* on the interface and the `owner`,
*inter-agent alignment failures* on the edge payload — §3's **Carries** column — and
*missing task verification* on `check` and the checker node. An outside measurement arriving
at the same joints is worth more than another argument from failure.

**And its load-bearing result is the negative one.** Better prompts, more explicit roles and
retries bought ChatDev **15.6%**, and the authors conclude the modes are **architectural
rather than bugs** — the same claim §1 makes about the two fields nobody draws. The section
is written as a review checklist, not a taxonomy to admire: per node, is the interface
stated, is there exactly one owner, and does the check run on something other than the
node's own claim of success.

**`governance.md` put per-tool authorisation at the moment of invocation, and there is a
strictly stronger control one layer earlier.** *The model cannot reason about capabilities
it does not know exist.* A tool absent from the schema cannot be invoked, argued for, or
probed for a bypass; a tool present and refused at call time is a negotiation, and
negotiations are won sometimes. Sub-agent isolation needs both halves — schema filtering at
construction **and** `message_history = None` at execution, because a sub-agent handed its
parent's transcript has been told about every capability you removed from its schema.

**Two numbers that point in opposite directions on purpose.** Eagerly loading every MCP tool
schema at startup consumed **40% of the context budget before the first user message**; a
metadata index with schemas fetched on selection takes it **under 5%**. Yet the same system
builds *its own* prompt and tool schemas **eagerly**, in the constructor. The rule is not
*lazy is better*: it is **eager for what you own and always need, lazy for what is foreign
and might not be used.**

**Approval fatigue is filed as a safety failure, not a UX complaint.** An approval system
with no persistence makes users re-approve the same operations every session, which produces
blanket auto-approval and defeats the safety system entirely — through the user rather than
through a bug, so nothing in the logs looks wrong. **A control that is asked too often is a
control on its way to being switched off.**

## v0.21.0 — the risk one tool cannot show you, and the money an iteration refund does not cover

Two findings, both of them about a rule that is right on one axis and silently assumed to
cover a second.

**Tool annotations are a risk vocabulary, and their defaults are asymmetric on purpose.**
`readOnlyHint` **false**, `destructiveHint` **true**, `idempotentHint` **false**,
`openWorldHint` **true** — so a server author who omits annotations entirely has declared
the *most dangerous* shape. That is the correct fail-closed choice and the opposite of what
most authors think they are doing: annotation **narrows** an assumption, silence widens it.
And every one is a hint rather than a contract — the specification says a client must treat
them as untrusted unless the server is, so an annotation may inform a UI or a policy default
and may never be the thing that decides whether a destructive call runs.

**The lethal trifecta now has a name here.** Private data, untrusted content, and the
ability to communicate externally: any two are safe, all three in one session are an
exfiltration path that no prompt-level instruction reliably closes. It lands in
`agent-harness/references/tools.md` rather than in a permission section for a structural
reason — **it is a property of the tool set assembled in a session, so per-tool analysis
cannot see it by construction.** Every tool can pass its own review and the combination
still be unsafe; adding a `fetch(url)` beside a private-data reader closes the triangle and
will not look like a security change. `agent-interop/references/gateway.md` gains the
composer's half: a gateway's whole value is assembling many servers into one surface, which
is exactly the operation that can create a risk none of its inputs had, so **granting a role
one more server is a trifecta question, not only a least-privilege one.**

**Refund the iteration, charge the money.** Our loop refunds an iteration on a recoverable
provider error — a 502 should not consume one of the ten attempts. That is right, and it
says nothing about money: the provider still billed the call. A response that arrived and
then failed to parse was generated, metered and charged. The observed failure is precise —
a harness charged its cost on the **success path** of `query()`, so a format error meant the
cost was never added, and the code compensated inside the exception handler. Where a cost
ceiling is the *primary* bound (that harness ships `cost_limit = 3.0` with the step limit
**off**), a leak there is a leak in the only guard. Accounting belongs in a `finally`, and
**a budget that under-counts is worse than one that over-counts**: over-counting stops a run
early and visibly, under-counting is invisible until the invoice and biases toward the
failing runs, which are the expensive ones.

## v0.20.0 — what a trajectory cannot carry across a vendor, and where the capability goes

Three findings from the harvest, all landing on the same question: **which model does what,
and what survives when that changes mid-run.** §6 shipped three traps about routing, and all
three quietly assume the *request* is what moves.

- **A trajectory carries a vendor credential, and it may not be attached to the reasoning.**
  Tool calls and results are portable — different structure, same meaning, re-render and
  send. Reasoning is portable *text* plus a **non-portable credential** the vendor attaches
  to prove the reasoning is its own, and vendors disagree on what they demand: one end
  validates nothing, the other rejects any credential it did not issue. The credential
  sometimes sits on the **tool call** rather than the reasoning — which is why *"just strip
  all reasoning before failing over"*, the policy that sounds safest, is the one that
  produces a 400. Store trajectories in a neutral internal format, keep the text, discard
  the credential, re-render per vendor at send time, and put the failover boundary
  **between turns**. A fallback chain never exercised mid-trajectory has not been tested: a
  green health probe answers a question about the endpoint, not about your history.
- **Capability is not spent evenly — the planner is the bottleneck.** *Plan-and-Act*
  (arXiv:2503.09572) found that with good enough planning a relatively simple executor
  suffices, and with a wrong decomposition every downstream executor is building on a false
  premise; their 54% on WebArena-Lite came from improving the **planner**, not the executor.
  So the strongest model and the most carefully written prompt go to the **manager**. It
  also says where to look when a multi-agent system underperforms: **a weak plan is
  invisible in every executor's transcript**, because each one did its own step correctly.
- **Steps the agent cannot see buy nothing.** Standard agents have no budget awareness, so
  at **300 steps** they still plateau at roughly what they achieve at **30**. A
  max-iteration guard is the floor of this rather than the mechanism — it stops the spend
  and never changes the behaviour that led there.

**And the second displacement in two releases.** The body was at 4609/4750 after v0.19.0
bought that headroom back; these three lines would have left **5 tokens**. §1's context
dataclass and sub-agent base class moved to `references/patterns.md`, beside the loop
listing that went there in v0.19.0, landing the body at **4631/4750**. That is now twice in
a row that an addition has cost a displacement, which is the auditor's own signal — *the
answer then is a split, not a trim* — and it is filed rather than absorbed again.

## v0.19.1 — the class the umbrella had been catching for us, twice

`B-126`'s board row shipped in v0.19.0 with **nine cells against the eight its header
declares**, and the umbrella's validator refused the re-pin. That is the **second** time in
three releases: `B-124` did the same in v0.18.0, also caught by the umbrella rather than
here.

**A class seen twice becomes a script.** `check_ledger_tables_keep_their_shape()` counts the
cells of every row in `docs/evidence/*.md` against the header its table declares, splitting
on an unescaped `|` exactly as a reader does — so a member now refuses what a sibling had
been catching on its behalf.

**It found a pre-existing defect on its first run**, older than either of mine:
`verification.md`'s row 016 quotes a shell pipeline inside backticks — `… \| grep -c '^ - name:'`
— and that bare `|` had been splitting the row into five cells since it was written.

**Both of my own breakages were the same underlying mistake, and it was not markdown.**
v0.18.0's came from a grep pattern pasted into a cell. This one came from a Python edit
where adjacent string literals were written across lines *without parentheses*, so only the
first fragment bound to the variable and the replacement left an orphaned tail — carrying a
bare `|` with it. The row was malformed because the edit that wrote it was silently partial.

## v0.19.0 — the prompt cache is an architectural constraint, and the gate that never watched the body

Fourteen findings from nine independent bundles of the 2026-08-31 harvest said the same
thing, and this pack had **zero** coverage of it: `grep -riE 'kv.cache|prefix cache|prompt
cach|cache hit|cacheable'` over all four skills returned nothing.

**`agent-orchestrator/references/kv-cache.md`** is the missing layer. Its spine is one
directional rule — *the earlier a change lands, the more cache it invalidates* — from which
the append-only discipline stops being a style preference and becomes arithmetic:

- A `Current time: {{now}}` line added to a system prompt at **100,000 conversations/day**
  took TTFT from **0.5 s to 3–5 s** and **nearly doubled the monthly bill**. Nothing else
  changed; the line simply sat early in the prefix.
- **N binary runtime conditions in front of the cache boundary produce 2^N cache
  populations.** Three innocuous ones — OS × debug × locale — turn one warm cache into eight
  cold ones.
- The named invalidators, including the two that read as architecture rather than mistakes:
  a **role switch that replaces the system prompt** buys a hard tool boundary and pays the
  prefix for it, where a skill keeps the prefix and gives an instruction the model may
  ignore; and a **hot-loaded plugin** owes its documentation a KV-cache impact, not only a
  behavioural one.
- Four things that look like optimisations and are not, with the measurement that settles
  each: sorting tools by usage frequency costs the prefix and buys **almost no
  tool-selection accuracy**; per-request few-shot retrieval guarantees a permanent miss;
  `defer_loading` works by keeping definitions out of the *prefix* rather than out of the
  request; and "manual concatenation breaks the cache" is **false** — caching is over bytes,
  and the real cost of flattening is an out-of-distribution format.

**The architectural error it corrects.** SKILL.md §10 said the prompt is rebuilt per request
from live capability flags "so the two can never disagree" — right for correctness, silent
on cost. It now states that rebuilding is free **only while it is byte-identical**, and that
a capability change mid-session is appended rather than written into the prefix.

**Four of the compaction ladder's five rungs were labelled `free`, and none of them is.**
`context-engineering.md` gains a **Cache** column: every rung edits history, so every rung
invalidates from its replacement point. The consequence is a scheduling rule — compact in
batch at a threshold, never every round — because a per-round compactor pays a full
re-prefill each round to save tokens it had already paid for once.

**Displacement, not deletion.** The body sat at **4749 of the 4750-token working limit** —
one token of headroom — so the §10 correction was paid for by moving the Data Verification
Protocol into `agent-harness/references/system-prompt.md`, which is where §10's own text
says prompt *content* belongs. A protocol sitting in the wiring section had contradicted the
boundary its section drew.

**The ceiling was enforced, but only where nobody was looking.** CI's *House skill audit*
job runs `make-skill`'s auditor and fails on the headroom GAP — it caught this very release
and is why the body was displaced rather than shipped over the line. What was missing is the
**local** half: `npm test` measured nothing, so a file could sit one token from the edge
through any number of local runs and only find out on a push. `test/validate.py` now fails
hard at the 5000 platform budget and **reports** at the 4750 working limit, on every run,
pass or fail — a warning printed only beside a failure is invisible on exactly the runs where
it can still be acted on. Its estimator is deliberately cruder than the auditor's and errs
high (~4947 against ~4804 for the same file), so it warns early and never late.

**Headroom went up, not just under the bar.** The §2 tool-calling listing moved to
`references/patterns.md` — the body keeps the six steps and the guard, the reference carries
the code — taking the body from **4749/4750 before this release to 4609/4750 after**, with
the cache reference added rather than at its expense.

## v0.18.2 — the card lost eleven characters and the check that watched it counted bytes

`docs/assets/social-preview.png` — the image every link to this repository renders —
had its eyebrow line **cut off at the canvas**. The line is generated from the umbrella's
`role` cell for this pack, 91 characters of it; at the smallest scale the renderer will
use, that needs **1354px of a 1200px canvas**. Eleven characters were never drawn. The
card read *"…AND THE WALLET UNDER"* and stopped.

Verified here rather than taken on report: decoding the committed PNG puts accent ink in
column **x=1199 of 1200**, and re-running the renderer's own metric confirms the pen would
have finished at x=1354 with `" LLM RESALE"` past the edge. **No scale fixes it** —
`fitScale` floors at 2 and was already there — so the text itself had to get shorter.

**The role string is now 60 characters:** `orchestration, prompts, evals, protocols, and
the LLM wallet`. It names all four skills where the old one named three (the harness was
missing from its own pack's one-line description), and it paints to x=919, leaving 196px
— 19% — of margin inside the content box. The umbrella owns that cell; this release ships
the card rendered from it, and the pin that makes them agree is the umbrella's.

**The sensor gap is the real repair.** `test/social_preview.py` checked the PNG
signature, the chunk order, the byte count and the dimensions — and was green over a
clipped card for as long as one existed, because none of those readings is about text.
`test/card_ink.py` decodes the image and measures where ink actually lands: every painted
pixel must sit inside the content box, with exactly one deliberate exception (the accent
bar that bleeds to the left edge), and the bar must be *present* so a blank or
mis-decoded image cannot pass by having nothing in the gutters. Clipping cannot hide from
it — losing even one glyph means the line already painted 70px into the right gutter.

Watched failing before it was believed: the guard refuses the previously committed card
by name (*"accent paints at x=1199, y=190 — 84px past the right edge of the content box …
and reaches the canvas edge, so characters were cut off entirely"*), and the old check
accepts the same file. A new negative self-test in `validate.yml` plants one pixel in the
last column of a repo copy and requires `test/social_preview.py` to refuse it, with
`plant_guard.py verify` confirming the plant landed.

`test/card_ink.py` is a separate module **on purpose, and must stay one**:
`test/social_preview.py` is a shared mechanism across nine repositories, and the
umbrella's divergence check stops comparing copies that fall below 90% similarity — for
all nine at once. Inlining a PNG decoder there would have disabled that guard on eight
repositories that never asked for it. The shared file gains two lines; measured
similarity to its eight siblings is **0.9133** against the 0.90 floor.

Closes board row **B-118**, deferred from v0.17.1 by coordinator decision.

## v0.18.1 — the board row a sibling's gate refused

v0.18.0's B-124 row landed in the **wrong table** — the board carries two, an
eight-column ledger and a three-column *"Open, and why"* — and it was appended to the
file's end, which is the second one. It also carried an unescaped `|` inside a grep
pattern, so even in the right table its columns would have shifted and `Status` would
have read as whatever landed in its place.

**This repository's own gate passed it.** `npm test` here was green on the broken row;
the refusal came from `sshlg-skills`' validator reading this submodule's board during a
re-pin — *"row B-124 has 12 cells against the 3 its own header declares"*. A member's
board is checked by the umbrella, not by the member, and that asymmetry is why a
documentation defect reached a tag.

The neighbouring rows already showed the convention: `AG-06` and `AG-06b` carry escaped
`\|` inside code spans and count correctly. The fix follows them.

## v0.18.0 — how many runs before a difference is real, and the trajectory rule between its two measured edges

`agent-evals` shipped 315 lines of doctrine about **what** to assert with **no
`references/` directory at all**, and said nothing anywhere about how many times to run
anything. A skill whose whole job is answering *did it get better* had no way to say
whether a number was a result or noise.

**`references/statistics.md`** is that layer, and every figure in it was recomputed rather
than quoted:

- `SE(p) = √(p(1−p)/n)` — at n=100, p=0.70 the 95% band is **±8.98 pp**, so a 73%-vs-70%
  comparison on a hundred cases is a number inside its own noise. Error falls as `1/√n`,
  which makes the remedy *more tasks*, not more argument.
- **`pass@k` and `pass^k` differ by 91 points on the same agent** — at p=0.6, k=5 they are
  99.0% and 7.8%. The first is a capability ceiling a human picks from; the second is what
  a payment or a permission change needs. An operation with side effects may not "retry
  until it works", so `pass@k` is not available to it as a metric at all.
- **Trials are not independent, and the published data proves it.** τ-bench's airline
  Pass^k for claude-3-5-sonnet runs 0.460 → 0.326 → 0.263 → 0.225, where independence from
  Pass^1 would predict 0.460 → 0.212 → 0.097 → 0.045. Successes cluster by task, not by
  trial. So `pass^k` cannot be computed from `pass^1`, and Anthropic's `0.75³ ≈ 42%` is the
  right shape for an argument and the wrong number for a gate. **This one is ours** — it
  came out of recomputing the table rather than restating it.
- Pairing on the same tasks and the same 3–5 seeds with McNemar or a paired bootstrap,
  because the task-difficulty variance the previous point measures is exactly what pairing
  removes.
- **The harness is a variable**: 6 pp between the most- and least-resourced setups on
  Terminal-Bench 2.0 (p<0.01), moving within noise from 1× to 3× (p=0.40) and lifting ~4 pp
  from 3× to uncapped — because generous headroom lets the agent attempt strategies a tight
  cap forbids. Two caps measure two agents. The remedy is a floor *and* a ceiling.
- A ladder for what a given piece of evidence authorises next, ending on the rule people
  skip: **4/4 on a slice is not 100% system-wide.**

**§5's trajectory rule moved between two measurements rather than being deleted.** It read
*"Judge the trajectory, not just the answer. Right tools, right order, right arguments."*
Anthropic calls exact tool-order assertions *"too rigid … agents regularly find valid
approaches that eval designers didn't anticipate"*, with a worked case of an agent that
solved a τ²-bench booking task through a policy loophole and failed the eval while serving
the user better. But the opposite edge is measured too: a grader blind to the trajectory
misses **44% of safety violations and 13% of robustness failures**. So the rule now reads
*read the trajectory; do not match it* — assert what was produced and what changed, and use
the trajectory as a **set and a forbidden list** for the claims an outcome cannot carry.
§2's axis table lost its `→` sequence example for the same reason.

The single-step example keeps its *"must call `find_meeting_times` first"*, with a sentence
saying why: at that granularity the fixture **is** one decision, so ordering is the subject
rather than a proxy for it. Across a trajectory it stops being one.

# Changelog

## v0.17.1 — the evals run for the first time, and the tails go to zero

Wave-3 of the 2026-08-29 family audit (rows AST-05, AST-07, AST-08, AST-09, AST-10),
plus the two board rows wave 2 filed (AST-A1, AST-B). All fixes and docs — no
description or trigger changes, hence a patch.

- **AST-05: the eval suite is executed for the first time.** `test/evals/RESULTS.md`
  gains two dated rows — haiku and sonnet, 2026-08-31 — each a fresh blind subagent
  per trigger query against the family's 28 skill descriptions, plus all three
  scenarios scored line by line. Both models: 11/12 triggers. Scenario lines: 10/12
  (haiku), 9/12 (sonnet). Each miss is named — haiku false-triggered `agent-harness`
  on "rewrite this one system prompt so it sounds friendlier" (q09), sonnet answered
  `none` on the Russian harness-audit query (q04) — and the Method section states the
  protocol and its three limits rather than presenting the rates as clean-room.
- **AST-B: the generator-evaluator citation lands where the doctrine lives.**
  `agent-evals` §5a now cites Anthropic's *tuning a standalone evaluator to be
  skeptical is more tractable than making a generator self-critical* (read
  2026-08-30) beside the sentence making the same claim, marked as convergence
  rather than invention — beside the first executed eval run, as the board row asked.
- **AST-A1: the nine-subsystem coverage check is done and the row closes.** The ninth
  subsystem the filing row could not name is **Automation**; all nine map to existing
  doctrine with a `file:line` each, and the suspected identity/approval-policy gap
  resolves as a split verdict — approval policy covered (`governance.md`),
  authentication mechanics a named delegation (`layers.md:78-80`), not a hole. The
  map lives in the board row (`docs/evidence/backlog.md`), not in a new reference.
- **AST-07: the README stops counting its references.** "Twenty references" had
  drifted to 24 actual files within a week of being written; the aggregate count is
  dropped in favour of the per-skill counts that are still true, with the reason
  stated in place.
- **AST-10: the orchestrator's reference index lists all 11 references.** The three
  memory rows — `memory-architecture.md`, `memory-lifecycle.md`,
  `memory-landscape.md` — join the index table, each paraphrasing its own
  "Load this when" line.
- **AST-08: `license: MIT` in all four skill front matters** (was 1 of 4 —
  `agent-evals` alone carried it). Every front matter re-checked with
  `yaml.safe_load` after the edit.
- **AST-09: `$schema` in both manifests** — `claude-code-plugin-manifest.json` for
  `plugin.json`, `claude-code-marketplace.json` for `marketplace.json`, the two
  schemastore addresses that resolve (the third candidate, `claude-code-plugin.json`,
  is a 404 and two siblings currently point at it; referred, not copied).

## v0.17.0 — the descriptions stop colliding, and the claims get their dates

Wave-2 of the 2026-08-29 family audit (rows AST-02, AST-03, AST-04, AST-06, AST-11), plus
the harness-engineering externals read 2026-08-30.

- **AST-02: `agent-orchestrator` gives "checker node" back to `agent-evals`.** The quoted
  trigger appeared verbatim in both descriptions, so the router had two skills advertising
  one phrase. `agent-evals` owns it; the orchestrator's description already carries "a
  checker before convergence" in prose, which is the claim it actually makes.
- **AST-11: the single-word triggers "agent" / "агент" narrow to "agent system" /
  "агентная система".** A one-word trigger matching every sentence with the word *agent*
  in it is how a skill teaches the router to route around the boundary its own description
  draws ("Not for a single LLM call in a script"). The multiword triggers carry the load.
- **`agent-harness` advertises "ReAct loop" and "react pattern" instead of bare "ReAct"** —
  a phrase the umbrella's deferred hook trigger can carry without firing on every mention
  of the React framework. The body prose still explains ReAct by its own name.
- **AST-06: the harness↔orchestrator boundary names its four seams instead of claiming
  one.** `agent-harness` §Boundaries said the two skills "meet in one place" while the
  pack actually crosses at four: orchestrator §3 → harness `tools.md` (describing a tool
  vs assembling the list), orchestrator §10 → harness `system-prompt.md` (what the prompt
  says vs rebuilding it per request), harness static-or-dynamic → orchestrator
  `graph-engineering.md`, and `context-engineering.md` (compaction) vs `system-prompt.md`
  (filling). The rewrite states explicitly that shape-of-the-work doctrine has ONE home —
  `agent-orchestrator/references/graph-engineering.md` — and the harness intro stops
  claiming "the shape of the work" as its own ground, which was the sentence that made
  both skills owners of one table.
- **AST-03/AST-04: `agent-interop`'s undated external claims get their dates.** "Moved in
  the last twelve months", "SDKs and blog posts still document v0.3" and "its own overview
  page still introduces `binds`" sat undated inside the very section whose rule is *a
  protocol claim without a date is a guess* — all three now anchor to **2026-08-13**, the
  stamp every reference in the skill already carries. The neighbourhood table gains a
  "Verdicts as of 2026-08-13" line, since `test/validate.py` gates stamps only under
  `references/` and the table lives in SKILL.md.
- **`agent-harness` cites the outside term for its ground: harness engineering.** OpenAI's
  harness-engineering article and Anthropic's harness-design article (both read
  2026-08-30) name the layer this skill covers, with the measured leverage — ARC-AGI-3
  harness-level changes moved a fixed model 13.3%→38.3% at a sixth of the tokens (as
  reported 2026-08-30). "harness engineering" joins the description triggers: users will
  say it. The deeper work is filed, not done: board rows **AST-A1** (coverage check
  against OpenAI's nine-subsystem taxonomy, identity/approval policy the suspected gap)
  and **AST-B** (the dated generator-evaluator citation in `agent-evals`, deferred to
  evals day).

## v0.16.1 — the installers refuse the shadow, and the pack stops mis-selling itself

- **Both installers refuse to write plain copies over an installed plugin.** The family
  audit of 2026-08-29 reproduced the shadow live: a bare `npx @ssheleg/telegram-dev`
  created three plain copies in `~/.claude/skills/` while that plugin was enabled — and
  this member had **no plugin check at all**, in either installer, so a bare
  `npx @ssheleg/agent-stack` on a machine with the plugin would have shipped **four**
  shadows, one per skill, each serving its frozen version forever. `bin/agent-stack.js`
  and `install.sh` now implement make-skill v0.25.0's canon (`distribution.md`, "The
  installer must refuse the shadow it documents"): detect from the TARGET home's
  `installed_plugins.json` (keys are `<name>@<marketplace>`, and the two names differ
  often), keep the `marketplaces/` dir read only as the fallback signal, refuse with
  exit **3** and a remedy that names the spec read from the JSON
  (`claude plugin marketplace update agent-stack` + `claude plugin update
  agent-stack@<marketplace>`, plus the family launcher), offer `--force` as the recorded
  deliberate override, fail open on a missing or corrupt JSON, and gate only the
  `~/.claude` write — no other agent has plugins.
- **`test/installer_test.js` joins `npm test` and CI** — 11 cases against throwaway
  HOMEs: fresh / rerun-skip / `--force` / unknown-arg, plugin-present refusal (exit
  code, remedy text, nothing written — all three asserted), a differently-named
  marketplace in the remedy spec, corrupt JSON failing open, no false refusal on other
  plugins or an `agent-stack-extra` prefix-collider, the marketplaces-dir fallback, and
  the same matrix for `install.sh`. Watched failing before trusted: **7 of 11 red**
  against the pre-fix installers (`git stash` the two, run, pop). The suite follows the
  house residue rule — a failing case keeps its HOME, and the run ends by saying what it
  left. It replaces the inline fresh-HOME-only step in `validate.yml`, which is the CI
  shape that let the plugin-present case go unrun everywhere.
- **A successful install now says how the next version arrives** — the last line names
  `npx @ssheleg/agent-stack@latest --force` and the family launcher, in both installers.
- **AST-01: the plugin stops selling itself as two skills.** `plugin.json` and
  `marketplace.json` both opened with "Two skills: agent-orchestrator … and agent-evals"
  while the pack ships **four** — `agent-interop` and `agent-harness` were invisible in
  `claude plugin details` and on the marketplace. Both descriptions now name all four
  skills with what each covers.

## v0.16.0 — the whole survey, not just its taxonomy

v0.15.0 took the taxonomy and the named failure modes. This takes the rest: the write
path and the landscape, as two references under the spine that already exists.

- **`memory-lifecycle.md` — how an entry is made, changed and thrown away.** Five formation
  operations with the cost of each stated rather than implied: semantic summarization is
  *lossy by design* and wrong for evidence-critical tasks; structured construction buys
  multi-hop and pays schema rigidity; latent is a black box; parametric cannot be precisely
  removed. Summarization's two shapes fail differently — incremental drifts because each
  summary is built from the last, partitioned loses cross-partition dependencies — and
  **summarizing by fixed window is partitioned summarization with the worst partition rule**.
- **Updating is not consolidation.** One resolves conflict, the other abstracts, and a
  system needs both. The field's own trajectory is worth copying rather than rediscovering:
  early systems deleted the superseded entry and broke temporal continuity; the better
  pattern is **temporal annotation** — mark a validity window instead — which also makes the
  stability–plasticity decision reversible, and it has no general answer.
- **Consolidation has a cost this pack did not state**: it risks information smoothing, and
  the outlier it smooths away is often the entry worth keeping.
- **`memory-landscape.md` — build or adopt, measure, and what is not practice yet.** Around
  twenty-five open-source frameworks give you an index and leave you the judgement: what
  becomes a memory, when to retrieve, what to abstain on, what to demote. **Adopt for the
  index, not for the judgement.** Frameworks are compared by the axes that separate them
  rather than by a list that expires.
- Benchmarks are split into memory-oriented and long-horizon-that-stresses-memory, and the
  first question is neither: it is `agent-evals`' question — **what fails if memory is
  silently disabled?** A memory never queried and a memory that is empty score identically
  on every benchmark; only the retrieval log separates them.
- Frontiers are marked as frontiers, with one exception acted on: **expose memory operations
  as tools the agent calls.** It makes every memory decision legible in the trace, including
  the decision NOT to retrieve — which is the silent failure this whole subject is about,
  and which a background memory module cannot show you.
- Three things the pack deliberately does NOT implement are named as absent rather than
  quietly added: frequency-based forgetting, temporal annotation, dual-phase updating. Each
  is a real change to a mechanism in production, and a reference's job is to say what the
  options are, not to rewrite `patterns.md` from a survey.
- The citation now has **one home**. The member's own validator refused three files each
  repeating the pinned source — "a fact with two homes disagrees with itself on the first
  edit" — so the spine holds it and the siblings name it.

## v0.15.0 — memory architecture, and the axes the layer table does not have

- **`agent-orchestrator/references/memory-architecture.md`** — form, function and dynamics
  as the three axes of a memory decision, with the layer table demoted to what it is: one
  property of the answer. Source pinned with a read date — *Memory in the Age of AI Agents:
  A Survey*, arXiv:2512.13564v2, 13 Jan 2026, read 2026-08-27.
- **Retrieval was two mentions across 1,938 lines of references**, and it is four decisions:
  whether to retrieve at all and from which store, what query to retrieve with, which
  strategy runs the search, what reaches the prompt. The first is the one nobody
  instruments — an agent that overestimates its own knowledge and skips retrieval answers
  confidently from nothing, with **no error, no empty result and no latency spike**.
- **Facts are now separated from experience, and by entity.** Layers 3 and 4 are
  experiential; nothing in them is a factual store. A stale fact about the USER makes the
  agent rude, a stale fact about the ENVIRONMENT makes it wrong — one expiry rule for both
  is wrong twice.
- **Forgetting gains the long-tail trap.** Frequency-based eviction is the easy policy and
  the one that deletes the rarely-read entry preventing the rare expensive mistake. Where
  storage is not the binding constraint: demote, not delete.
- Also carried: forms beyond token-level and what each costs (parametric memory cannot be
  selectively deleted; latent memory cannot be inspected), why `agent-sync`'s leases are
  coordination rather than shared memory, and abstention under low-confidence retrieval —
  which needs a similarity floor, because semantic search always returns K results and an
  empty store looks identical to an irrelevant one.
- **§7 was split rather than trimmed.** The house auditor refused the first attempt at
  4981 tokens against a 4750 working limit and named the remedy itself. The context-budget
  trap, layer 0 carryover and workspace scale moved into the new reference; the body is now
  **4659 tokens — below the 4708 it sat at before any of this**.
- Discoverability, measured: against *"agent memory architecture: forms, functions,
  dynamics, retrieval, forgetting"* this skill ranked **8th** among installed skills and now
  ranks **1st**. The description is 965 chars, inside the 970-char working limit.

## v0.14.1 — the workforce axis: provider lifecycle and workspace-scale memory

(v0.14.0 was burned during release engineering: its tag landed on a commit a
protected branch could never reach, and the tag rules forbid deletion — so the
content ships as v0.14.1 and the dead tag stays as its own cautionary receipt.)

The orchestrator gains `references/provider-lifecycle.md` — where providers come
from and how one earns trust: produced-once/bound-many, the production pipeline
with its named-consumer gate, knowledge packs whose traps become planted
fixtures, the canary binding with recorded promotion, the two-extension-mechanisms
law, workspace lifecycle with the dependency projection, and fleet budgets with
the run scheduler. `patterns.md` gains the workspace-scale memory rules — the
journal spine, rebuildable projections with embedding-model versions, isolation
at the API, promotion with decay, memory-through-the-bundle. The harness audit's
tools track now asks what the agent was actually equipped with: required,
installed, loaded — three truths with two receipts. Distilled from the Passion
Code fabric design review of 2026-08-27.

## v0.13.5 — the shared seam is explicit

Both shared validators now state `diverges: none`, completing the umbrella
mechanism contract instead of leaving the constant seam implicit.

## v0.13.4 — shared guards identify their owner

The eval and social-preview validators now declare their umbrella-owned shared
mechanisms, so cross-repository drift is reported as one contract rather than
nine accidental copies.

## v0.13.3 — public contract, measurable before it is marketable

The repository now opens with one install path and one concrete request, carries a
reviewable `SKILL-CARD.md`, portable trigger and behavior evals, and a generated
1200×630 social preview. CI runs the pinned family skill audit, validates the eval
schema, watches its planted defect fail, and checks the preview. The eval suite is
authored, not presented as a model result.

## v0.13.2 — the residue scan stops answering for other runs

`test/residue.py` now tags every workspace with the process group that made it, and the
gate-wide scan reads only that tag. Scanning the shared `$TMPDIR` by prefix reported two
things that are not this run's leak: another session's trees — 37,301 entries under the
shared directory on 2026-08-24 turned a green suite red — and a tree a FAILING case in an
earlier run kept ON PURPOSE as its evidence, which poisoned every run after it. The split is
a pure function with fixtures for both directions, and what it excludes is printed rather
than dropped in silence.

The README told a reader to run commands the published package cannot run: it ships no
`test/` directory, so `python3 test/validate.py` resolves in a clone and nowhere else. Measured against the
published tarball on 2026-08-25. Shipping the suite does not fix it — the plants live in
`.github/workflows/`, which no packaging npm can express puts in a tarball — so the document
now names where the command runs instead of claiming it, beside a marker the umbrella's
validator reads. Naming a dead command is this family's own rule; claiming one is the defect.


## v0.13.1 — a citation into the manifesto is a phrase

Five references into the manifesto had rotted, and every rule they named was
intact — the worst shape a dead citation takes, because it still reads as a
receipt. `manifesto.md:419-422`, which this pack cited as the home of the four
priority axes, now holds *"The strongest is mechanical"*; the axes moved twenty
lines down when the document grew.

Converted to phrase anchors, each verified unique in the subject:
`:156` → *"one input, one job, one output, one owner, and its own completion
test"*, `:114` → *"you cannot connect it to the evidence graph later without
inventing the test"*, `:122` → *"The evidence graph says how the result will be
known"*, `:419-422` → *"How many agents, repositories, services, and owners meet
at the change"*, `:424` → *"These axes are not a fake numerical score"*.

`PRIORITY_AXES_SOURCE` was a constant holding one of the dead addresses; it holds
the phrase now.

Swept from the umbrella's conformance register in the same pass — R-003, run the
fix against its siblings rather than its instance. `seo-aeo-audit` got the four
axes this pack already had, in the other direction, on the same day.

## v0.13.0 — 2026-08-20 — the audit refused a score and computed one

`references/audit.md` said *"a prioritized change plan … **not** a score"* at `:20`, argued
at `:22-25` that *"a number compresses away the only useful information"*, and then computed
`P = blast × confidence / effort` at `:114` and ordered the plan by it at `:128`. The
manifesto backs the refusal in the same words (`manifesto.md:424` — *"these axes are not a
fake numerical score. They are a reason the team can inspect"*) and names **four** axes at
`:419-422`: impact, **irreversibility**, uncertainty, **coordination**. Two of them appeared
nowhere in the pack (`grep -ci irreversib` → 0, `grep -ci coordinat` → 0) and `effort` — a
cost, not a risk — had been substituted for both.

**Position taken: publish the axes, drop the arithmetic.** The number never did what its own
paragraph claimed — `3 × 1 / 3` and `1 × 1 / 1` both print 1, so two findings a reviewer
would rank very differently ranked identically.

Three more, each with its plant:

- **The ledger graded a tree, not an artifact.** Three sections said *unreleased* and
  *"the version stays 0.11.1 and the CHANGELOG is untouched"* over 35 rows reading
  `verified` — while v0.12.0 was tagged and published — against this file's own rule that a
  row sits at `never` until its check has been watched passing **on the shipped artifact**.
  Re-run against `git archive v0.12.0`, both commands exit 0.
- **Three of four skill descriptions were past the house working limit**, one with five
  characters of headroom before the platform's hard 1024. 1019 / 986 / 983 → **964 / 963 /
  970**, every trigger intact (19→19, 12→12, 14→14), and 970 is a gate now.
- **`test/plant_guard_test.py` leaked eight nameless temp trees per run and the gate said
  nothing.** `test/residue.py` is **ported** from `make-skill`, not rewritten; the shared
  pile went from growing to flat (2568 → 2576 measured, 0 growth from this suite).

**Three guards were wrong first, and watching them fail is the only reason that is known:**
the scalar check refused the paragraph that records the formula's removal; the ledger check
read its own citation as a claim; and its `shipped in vX` pattern was **lowercase-only**
while every real claim is capitalised — so it reported green over a file it had never read.

Also corrected: `checks = 9 + len(skill_dirs)` was a hand-bumped literal that five ledger
rows quote as evidence a guard was added. The true count at v0.12.0 was **10**, not 13.

Negative self-tests 19 → **26**.


## v0.12.0 — 2026-08-19

Three places where this pack's own doctrine disagreed with the Proof of Done manifesto it
is built on. Each was confirmed from *inside* the pack before anything was changed.

### The gate before every convergence asked how sure a branch was, never what it could show

The manifesto's checker contract is *arrived · matches its contract · **carries its
evidence** · does not contradict a sibling*. This pack named five things and substituted
**under-confident — a confidence signal below the bar** for the evidence item. In a family
whose first value is Evidence over confidence, and whose own text says "an uncalibrated
judge is an opinion with a number attached", the gate guarding every convergence never
asked what a branch could show.

Six mandatory items now, in run order, with `unevidenced` as item 3 — an assertion with no
receipt, explicitly distinguished from *wrong*. **Arrival is a count**, not an accident: a
never-returning branch is caught because it is missing, not because the host happened to
null it. The confidence signal is kept and demoted to a hint: **low confidence flags,
absent evidence blocks.**

### A node was defined by three of its five fields, and read as whole

`One input, one output, one job` — against the manifesto's five, which add **one owner** and
**its own completion test**. Both texts then gave the same justification in nearly the same
words, which is what let the abridged version read as complete.

Worktree isolation answers **when** — two writers cannot corrupt one file. Ownership answers
**whose** — which node's version is authoritative once the branches return. Isolation without
ownership loses nothing during the run and moves the loss to the merge, where a silently
one-sided merge is indistinguishable from a convergence that only ever had one answer. The
`check` field matches `task-pipeline`'s exactly — same name, same one-string rule, same
`parked` exemption — rather than inventing a second vocabulary for one idea.

### The suite that could never be authored up front had to gate the first release

`Never author the suite up front` read as an absolute because the pack had no word for the
other tier: `grep -ci observable` and `grep -ci requirement` both returned **0**. Taken as
written the rule made a first release ungateable — §3 names the offline suite "this is the
gate", and a suite that may never be authored up front cannot exist before there is
production to grow it from.

Two clocks now. The **observable** is a criterion, written before the implementation. The
**corpus** is a sample, grown from production. The original imperative survives word for
word and gains only its subject: *"Never author the suite up front — the corpus, that is:
the inputs."* Neither rule softens the other, because they govern different objects.

Each contract is declared machine-readably with a floor and named keys, so an item cannot
silently go missing again. Validator 10 → 13 checks; negative self-tests 15 → 19.

## v0.11.1 — 2026-08-16

**This pack was the one place nothing was looking.** The family umbrella's shared checker
had an early exit for a member carrying no routed triggers, and `agent-stack` is that
member — so when a sibling's front matter turned out to be invalid YAML (B-56: a
colon-space inside an unquoted scalar, which every regex-based gate in the family reads
happily and a real parser refuses), nothing here would have caught the same mistake.

`test/validate.py` now asks that checker, which no longer exits early: it validates the
shipped front matter of every skill first, and only then the routed triggers a member may
or may not have. The table it reads is not copied here, so there is nothing to drift.
Watched refusing a planted `Broken: now a nested mapping.` in `agent-orchestrator`'s
description, and green after restore.

## [0.11.0] — 2026-08-16

### Changed

- **`agent-orchestrator`'s body is under its own budget for the first time: 5670 →
  4728 tokens** against the 4750 the pack set itself, and by **splitting rather than
  trimming**. Three layers moved to where they belong instead of every section losing a
  sentence:

  - **`references/pipeline.md`** is new — the planned path and the interrupt that asks a
    person, which are one suspend-and-resume seen from two sides rather than two features.
  - **Observability folded into `references/runtime.md`**, beside the streaming contract it
    was the concrete half of. The body had the API and the reference had the two properties
    that decide whether it is a feed or a decoration; they are one thing now.
  - **Sub-agent retry and the learning cycles went to `references/patterns.md`**, whose
    mechanisms they were the surface of.

  The body keeps the decisions and the checklist keeps only what a heading cannot say. The
  v0.8.0 notes had already made this argument to justify a fourth skill and then the body
  absorbed a layer anyway; the budget is now stated in the file itself.

### Added

- **A check for one home per fact.** Every reference was checked for *existence* in both
  directions and nothing checked whether two of them **say the same thing**. On 2026-08-15
  the same six-row decision table was written into `agent-harness/SKILL.md` and into the
  graph-engineering reference in one afternoon — 50 shared twelve-word runs, found by
  measuring rather than by review. The floor is set above the legitimate maximum, measured
  after that duplication was removed: 12 runs is a skill quoting the rule it defers to, and
  20 leaves headroom for a longer citation while still catching a restated section.

  **It caught its own author within the minute.** Moving two sections into `patterns.md`
  left one rule in both homes; the gate refused, and the copy was deleted.

- **A seventh scanner detector, `declared-deps-ignored`.** A model with a `depends_on`
  field, and a loop over the collection in the order it happens to be stored: the plan says
  it need not be serialised, and then is. This pack shipped exactly that in its own
  reference until yesterday. Conservative — any sign of a topological pass anywhere in the
  file (`layers`, `kahn`, `toposort`, `in_degree`, a `ready` set) and it says nothing. Its
  entry in the blind-spot list is retired, because it is no longer blind.
  `self-test: 9/9` → **`11/11`** (eight plants, three clean fixtures).

- **`agent-harness` cites the static-versus-dynamic model instead of restating it.** The
  six-row table has one home, and it is the reference.

## [0.10.1] — 2026-08-15

### Changed

- **`graph-engineering.md`'s stamp names all three of its sources, and the two numbers that
  come from the third say so.** The file pins an article and Claude Code's changelog, and
  its execution section also states a concurrency cap and a lifetime agent cap that come
  from **neither** — they are the Workflow tool contract the host presents at runtime, a
  source with its own lifetime and no public changelog entry to check them against. A
  revision stamp that names two sources for a file carrying three is the exact defect the
  stamp exists to prevent, one level up. Both numbers now carry the instruction to read them
  back from the running host.

## [0.10.0] — 2026-08-15

### Added

- **`agent-orchestrator/references/graph-engineering.md` — deciding the shape of the work
  before doing it.** The pack could wire a loop, prove it behaved, connect it and tell it
  what to do, and had nothing to say about the question that comes before all four: *does
  this actually have to happen in a line?* Node and edge, the fake-edge test, the diamond,
  the two ways a diamond fails silently, the checker node, static versus dynamic, and the
  cost table that says when a graph is not worth building.

  Sourced from *Graph Engineering with Claude*
  (`https://x.com/Mahaximus_/status/2082442856417956173`, published 2026-07-29), and the
  link is kept so the original can be re-read rather than remembered through the summary.
  Four sections are **this pack's** and are marked as such in the file: what the host
  actually runs, the barrier distinction, what a checker costs, and auditability as a hard
  rule rather than a preference.

- **What Claude Code actually executes, with version evidence.** The source's one
  operational claim aged out six weeks after publication: the `workflow` keyword it names
  was renamed to `ultracode` in **v2.1.160**, and the YAML it shows is a way of describing
  a graph in a prompt rather than a syntax the host parses — the execution contract is a
  script whose primitives are `agent()`, `parallel()` (a barrier) and `pipeline()` (none).
  Every claim in that section carries the `v2.1.x` changelog entry that establishes it,
  which is why the correction reads as a dated fact rather than as an error by the author.

- **`agent-harness` — *Static or dynamic, the second question*.** The workflow-versus-agent
  table decided one thing and left the other open. Six rows, and one of them is hard: a run
  that has to be auditable is static, because a graph that picks its own next nodes produces
  a shape nobody drew, and then *"here is the design"* and *"here is what happened"* stop
  being the same document.

- **`agent-evals` §5a — the checker node as an evaluator that runs inside the graph.** Its
  five catches split three code checks and two judge calls, so §5's *cheap checks first*
  applies to a position in the graph rather than to a suite. And the part that makes it eval
  work: **a checker that has never rejected anything is a finding, not a reassurance** — its
  verdicts are scores with a source, and its rejection rate belongs on the same dashboard as
  its pass rate.

- **A sixth scanner detector, `unguarded-fanout`.** `asyncio.gather` with no
  `return_exceptions=True`, or `Promise.all` with no `allSettled` and no per-branch
  `.catch`: the first sibling to fail cancels the batch, the others' completed work is
  discarded, and the node consuming the results cannot tell a failed branch from an empty
  one. Conservative like the rest — the capturing form anywhere in the file silences it.

### Changed

- **The self-test proves silence as well as noise.** `PLANTS` and `CLEAN` replaced the
  single dict, because one detector now reads two languages and needed a plant in each, and
  because a detector that fires on the defect *and* on its fix has no discriminating power.
  A fan-out that **does** capture its branches is now a fixture the pass must stay silent
  on. `self-test: 6/6` → **`9/9`** (seven plants, two clean fixtures), counted by running it.

- **`agent-orchestrator` §5 no longer contradicts its own data model.** `PlanStage` declared
  `depends_on` and the executor beside it walked `plan.stages` in list order — a plan that
  went to the trouble of saying it need not be serialised, serialised. It now executes in
  dependency layers (Kahn), gates a layer of more than one on the checker before anything
  consumes it, and `ExecutionPlan` grows the `layers()` that makes the declaration mean
  something. A cycle fails the plan rather than deadlocking the run.

### Removed

- **The hardcoded context-window table.** `references/patterns.md` carried nine vendor model
  ids with their windows and a `DEFAULT_CONTEXT_WINDOW` of 16 000. Every number was correct
  when written and none survived: ids were renamed, long-context variants shipped under the
  same family name, and a system reading that table would size its budget for a window an
  order of magnitude smaller than the one it was given. Replaced by the resolution order —
  configuration, then the provider, then a conservative floor **with a loud log line** — and
  the check is mechanical: no vendor model id remains anywhere in the shipped skill text.
  Two illustrative ones in `SKILL.md` and `llm-proxy-billing.md` went with it, because a
  class fixed in one place and left in two others is not fixed.

- **Two duplicated homes.** §8's learning tables and §10's prompt-assembly snippet restated
  what `references/patterns.md` and `agent-harness/references/system-prompt.md` already own.
  Both now state the decision and point at the home. `SKILL.md` is **502 lines / 5670
  tokens** against a 4750 working budget — the number is counted, it is over, and the next
  addition to this body should split rather than absorb.

## [0.9.0] — 2026-08-15

### Added

- **`agent-harness/references/pi.md` and `pi-sdk.md` — the harness doctrine as a worked
  implementation.** Every other reference in that skill states a rule; **Pi** is small enough
  to read and complete enough to have made each of those decisions in public. So each section
  says what Pi does and then **which rule it is an instance of** — the second half is the
  point, and where Pi disagrees with this pack, that is said rather than smoothed over.

  Read from `pi.dev/docs/latest` on 2026-08-15: sixteen doc pages plus the package source.
  All sixteen verified reachable (`200`); the only non-resolving URLs in either file are the
  two deliberate placeholders inside custom-provider examples.

- **`pi.md`** — the four ways to run it; **sessions as a JSONL tree** (8-hex `id`, `parentId`,
  version 3, `BranchSummaryEntry`) matched to *time travel and forking* in
  `agent-orchestrator/references/runtime.md`; **compaction with the real numbers**
  (`contextTokens > contextWindow - reserveTokens`, defaults 16,384 and 20,000, tool results
  truncated to 2,000 chars while summarizing) matched to the compaction ladder, with what the
  ladder adds that Pi leaves to you; settings precedence that **merges rather than replaces**;
  skills, prompt templates and packages; and the trust model.

  Its sharpest section is **the deliberate absence of a sandbox**, quoted: *"prompt injection
  from repository files … is expected local-agent risk and cannot be reliably prevented by
  pi."* That is `layers.md`'s delegation thesis stated by the project itself — and for an
  audit it changes the finding, because "no permission model" here is a delegation, not a
  defect. Three containerization patterns are compared by **where credentials end up**, which
  is the question that actually decides between them.

- **`pi-sdk.md`** — `createAgentSession()`, `ModelRuntime`, `SessionManager`, `defineTool()`,
  `DefaultResourceLoader`; the RPC protocol with its command groups, its full event lifecycle
  and the **`\n`-only JSONL framing warning**; JSON mode's delta-only records and why;
  the `ExtensionAPI` surface; and **the eight seams** — `tool_call` (can block),
  `tool_result` (a middleware chain), `context`, `before_agent_start`, the three provider
  hooks, and the compaction pair — each matched to the doctrine it lets you implement.
  `tool_call` blocking is called out as the single most important one for an audit: it is
  where a per-tool, per-caller policy can actually live.

- Noted with its evidence and its limit: **Pi discovers skills from `~/.agents/skills/`**,
  which on this machine is the ssheleg hub — 72 entries, every family skill carrying the
  `name` and `description` front matter Pi requires. Stated as a fact about the path and the
  front matter, **not** as an observed load: Pi is not installed here. The reference also
  names Pi's documented divergence from the Agent Skills standard (a skill name may differ
  from its directory) and warns that `make-skill`'s validator enforces the strict rule.

### Changed

- `references/layers.md` points at the two new files as the worked example of the kernel
  layer it describes abstractly.
- `agent-harness`'s description gains the embedding triggers (`agent SDK`, `embed an agent`,
  `Pi harness`, `встроить агента`) — 807/1024, inside the family's 970 working budget. The
  repository's own front-matter gate caught a first draft at 1066 and refused the write.


## [0.8.0] — 2026-08-14

### Added

- **`agent-harness`, a fourth skill — the layer between the loop and the model.** The pack
  could wire an agent (`agent-orchestrator`), prove it behaved (`agent-evals`) and connect
  it to other processes (`agent-interop`), and said nothing about **what the agent is
  told**. Five references and a scanner. It runs in both directions: building a harness and
  auditing somebody else's are the same checklist read forwards and backwards, which is why
  the audit lives here rather than in a sixth skill.

  It is a fourth skill rather than a section because `agent-orchestrator`'s body is
  **489 lines / ~4761 tokens** — already past the 4750 working limit — and could not absorb
  a paragraph, let alone a layer.

- **`references/system-prompt.md`** — the right altitude (hardcoded branches on one side,
  vague hope on the other), what actually belongs in a system prompt in order of behaviour
  bought, **enumerating the vocabulary** so an agent stops inventing `pending` and `to-do` in
  the same run, injecting what the model cannot know, and flexible-while-learning versus
  strict-in-production. Plus the three things reasoning models changed: **do not add
  chain-of-thought** (it can degrade instruction-following), give goals rather than
  procedures, and treat reasoning effort as a per-stage dial.

- **`references/tools.md`** — the agent–computer interface. Fewer tools than instinct
  suggests, namespacing, and the description as the product: a worked before/after where the
  strong version names *when*, *what it costs*, *how to narrow*, and **the neighbouring tool
  it is confused with** — the highest-value sentence in a tool definition and the one almost
  nobody writes. Then meaning over identifiers, token efficiency as a correctness issue,
  errors that teach, and **poka-yoke** — changing the interface so the wrong call cannot be
  made.

- **`references/techniques.md`** — fifteen techniques with a **verdict each for a production
  loop**, not a benchmark score. ReAct is the agent loop and its under-quoted failure is that
  non-informative results derail it; reflection is strong exactly where a cheap objective
  signal exists and is a second opinion from the same source where it does not; Tree of
  Thoughts is almost never worth its combinatorics. Ends with an ordered five-question
  chooser.

- **`references/layers.md`** — the question that resolves most framework arguments (*which
  layer am I working at*), what a harness owns, and the design position that **permission
  boundaries usually belong to the environment**: a harness that also claims to be a sandbox
  is claiming a guarantee it cannot keep from inside the same process.

- **`references/audit.md`** — seven tracks, three evidence tiers (**measured / documented /
  judgement**, never inflated), computed priority, and a report shape that ends in a plan
  rather than a score. The finding that ends most audits early is stated first: no evals
  makes everything downstream unfalsifiable, including the audit.

- **`scripts/audit_agent.py`** — the mechanical half. Five conservative detectors
  (unbounded loop, empty tool description, swallowed error, missing timeout, duplicated
  model literal), each requiring the file to show **two** independent signs of an agent, each
  finding carrying `file:line`. It always prints **what it cannot see** and a **denominator**,
  because `read: 1` alone looks like a broken pass while `1 of 4261` is itself a finding.
  Virtualenvs are skipped by their `pyvenv.cfg` marker rather than by name — a real
  repository met during testing kept 4249 of its 4261 files in `myenv/`, and was excluded
  only because `site-packages` happened to be listed too.

### Changed

- **`PROTOCOL_PINNED` now covers `agent-harness`.** Its references document guidance that
  moves, so each carries `**Spec pinned:** … · read <date>` and the build fails without it.
- **CI runs the scanner's own self-test**, and asserts that a real-tree run discloses both
  its blind-spot list and its denominator — a scanner that could stop disclosing would be a
  scanner nobody could calibrate.


## v0.7.2 — the plants say whether they landed, and two of them were not

Eight negative self-tests asserted inline, in Python, that their edit had happened —
which works, and is the **fifth** careful copy of an idea this family already scripted.
`plant_guard.py`'s own docstring was written against exactly that shape: five hand-written
variants produced five different bugs, one of which reached a pull request.

Adopting the shared implementation found two plants that were doing nothing at all.

### Fixed

- **`cp -R . /tmp/x` into an existing `/tmp/x` nests the tree instead of replacing it.**
  The plant then edits a file left by the previous run, and `touch` on a file that already
  exists changes neither content nor mode — so *a reference nobody links* and *stray
  SKILL.md* both planted nothing, the validator honestly passed, and the step would have
  reported a healthy guard as broken. CI is always fresh, so this was invisible there and
  only ever bit the machine the plants were written on. Every copy is now `rm -rf`'d first.

### Added

- **`test/plant_guard.py` and its nine fixtures**, shared with `make-skill`, the umbrella
  and `seo-aeo-audit`. It compares content **and permission bits**, because the variant
  that shipped compared bytes against a plant whose whole effect was `chmod`.
- **Every plant wrapped in `snap` / `verify`**, the description being the step's own name,
  so a refusal names which plant died.
- **A negative for the guard itself**: an unchanged copy must be reported, not passed.

All eight plants were then watched landing on the machine they were written on.

All notable changes to this project are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [SemVer](https://semver.org/spec/v2.0.0.html).

## [0.7.1] - 2026-08-14

A red `validate` could not stop a publish anywhere in this family, and one member
proved it: on 2026-08-12 `sheleg-dev` tagged v0.4.1 while its own validate run for that
exact tag **failed**, and npm served 0.4.1 four minutes later.

### Fixed

- **The release now runs the whole validate suite before anything is published.**
  `validate.yml` gained a `workflow_call` trigger and `release.yml` calls it with
  `needs: validate` — the release runs *after* the real suite rather than beside a copy
  of it. **Not one plant is duplicated:** each still has exactly one home.
- **A guard keeps the connection there.** It fails when the trigger, the call, or the
  `needs` goes missing — calling the suite without depending on it lets the jobs run in
  parallel, which looks gated and is not. Watched failing against the planted removal.

Proven end to end on `sheleg-dev` v0.4.3 before it reached here: the release run shows
`validate / validate` completing first, then `release`, then `publish`.

## [0.7.0] — 2026-08-14

### Added

- **`agent-interop`, a third skill — the protocol layer between processes.** The pack
  could build an agent (`agent-orchestrator`) and prove it behaved (`agent-evals`), and
  said nothing about how either talks to anything outside its own process. Six references:
  MCP's wire surface, running many servers at once, shipping a server so a client can
  actually reach it, the registry, A2A, and the gateway layer. It is its own skill rather
  than a reference under `agent-orchestrator` because both existing descriptions sit at
  ~91% of the 1024-character budget — measured, not estimated — and "write me an MCP
  server" matches neither of their triggers.

- **`references/mcp.md`** — MCP pinned at revision `2026-07-28`, written around the part
  that breaks code written from memory: the protocol is now **stateless**, the `initialize`
  handshake is gone in favour of `server/discover`, and version plus capabilities ride in
  `_meta` on every request. The full deprecation register with migration paths —
  **sampling, roots, logging and dynamic client registration are all on the way out**,
  which is precisely the set an older model reaches for first. Plus notifications as opt-in
  `subscriptions/listen` streams, `ttlMs` / `cacheScope` caching, and the fact that a
  failed tool arrives as `isError: true` inside a 200.

- **`references/mcp-scale.md`** — the two distinct costs of many servers and the pattern
  for each: progressive discovery for *when* definitions enter context (with the published
  1–5% threshold), programmatic tool calling for *how* tools are invoked. Includes the
  interaction that turns a clever discovery scheme into a regression — most providers cache
  the prompt prefix **including the `tools` array**, so mutating it mid-conversation can
  cost more than the definitions it removed.

- **`references/mcp-ship.md`** — mounting a server inside an existing app, transport-level
  auth, client config in both forms, and the 404 that is really FastMCP's double path.
  Relocated from `make-skill`, where it had been describing a protocol rather than a skill.

- **`references/a2a.md`** — A2A 1.0 under the Linux Foundation: agent cards and the
  `/.well-known/agent-card.json` path, the full `TASK_STATE_*` enum with terminal states
  marked, three protocol bindings with their REST method mapping, and the v0.x→1.0 rename
  spelled out so inherited code is recognisable on sight.

- **`references/registry.md`** — `server.json`, reverse-DNS namespaces and the Ed25519
  DNS/HTTP challenge that proves one, the publish flow with its three named failure modes,
  and the registry's three refusals: no private servers, not for direct host consumption,
  not designed for self-hosting.

- **`references/gateway.md`** — what a gateway must do that an API gateway does not, stated
  vendor-neutrally, with agentgateway as the named reference implementation. Includes the
  federation trap that bites later: `prefixMode: conditional` renames every tool the day a
  second target is added.

### Changed

- **The validator now enforces a revision stamp on protocol references** (`PROTOCOL_PINNED`
  in `test/validate.py`). Prose about somebody else's specification ages silently — a
  reader cannot tell last year's handshake from this year's, and a model writing code from
  it is confidently wrong with no signal anywhere on the page. Every file under
  `agent-interop/references/` must open with `**Spec pinned:** … · read YYYY-MM-DD`, and
  the date must be a real one. Two negative self-tests, both anchored on the stamp's shape
  and both asserting they planted something.

- **`test/validate.py` no longer reads `other-skill/references/x.md` as a link of its own.**
  A bare `references/x.md` means this skill's file; a path-qualified one is prose about a
  sibling. Without the lookbehind, stating a boundary against another skill — which
  `agent-interop` must do — failed the build over a file it never claimed. The existing
  dangling-link plant proves the narrowed pattern still catches the real case, and a second
  plant proves it inside the new skill.

- **The installer functional test asserts every shipped skill installs**, by enumerating the
  skills directory rather than naming files. `bin/agent-stack.js` already enumerated;
  nothing proved it kept doing so.

## v0.6.1 — 2026-08-13

Two CI fixes that had been sitting on `main` unreleased ship here, and the half of
standing instruction #6 that was missing arrives with them.

### Fixed

- **Two plants used `sed -i` and were no-ops on macOS.** BSD sed requires an argument to
  `-i`, so they errored and changed nothing; they could only ever be exercised in CI.
  Converted to Python — the rule `task-pipeline` has enforced on itself for months.
- **Every plant now asserts that it changed the file.** The 2026-08-13 commit
  *anchor the description plant on the file's shape, not its wording* applied one half of
  instruction #6; this applies the corollary to the rest, so a plant that stops landing
  says `PLANT DID NOT LAND: <why>` rather than reporting a healthy guard as broken.
- Also shipping, previously merged and unreleased: *one CHANGELOG-extraction pattern for
  the whole family* (B-11), which is why this release can be cut at all.

All six plants verified by running them locally: each lands, and each makes the
validator fail.

## [0.6.0] — 2026-08-12

### Added

- **`references/runtime.md`** — the layer most orchestrators assume rather than
  specify, and the one this skill was quietly missing. **Checkpoint every iteration,
  not just the stages a human reviews**: the multi-stage path persisted and could
  resume, the simple tool-calling path persisted nothing, so a crash lost the run that
  executes most often — an asymmetry, not a design. Then one interrupt/resume contract
  instead of the two mechanisms the body had for one idea (`ask_user` and a stage
  checkpoint); the four double-texting policies and why interrupt and rollback differ
  in what the transcript looks like afterwards; streaming with event ids so a dropped
  connection rejoins instead of watching nothing for ninety seconds; forking a past
  checkpoint, which debugs through the real loop rather than a reconstruction that may
  not share the bug; stateful versus stateless schedules; and the seven cross-cutting
  concerns welded into the loop pulled out as ordered interceptors — where **order is
  semantics**, because redaction after summarisation redacts a summary that already
  leaked.

- **`references/governance.md`** — permission, where `llm-proxy-billing.md` is cost.
  **The greatest risk is usually not what the model says but what the agent can do**,
  so the four boundaries get four control sets: model call, tool call, external server,
  and agent-to-agent — the last being the one designs miss, since a sub-agent
  inheriting its caller's authority silently widens every permission. The guardrail
  taxonomy in order of reliability, and its honest limit: every content check is
  probabilistic, so anything consequential takes a deterministic limit or a human, never
  a classifier's confidence. Why an audit row without a **policy version** cannot prove
  a control was applied. Cost attribution as a hierarchy, because "which team's agent
  did this" is unanswerable from a flat tenant id. Failover that must be
  policy-equivalent rather than merely available — a chain that silently fails into
  another jurisdiction does it precisely when nobody is reading logs. Fail-open versus
  fail-closed per workload. And blast radius: a sandbox protects the host, not the
  sandbox, and credentials never enter it.

### Changed

- **The References table is an index again.** Each reference now opens with its own
  `Load this when` line, so the trigger has exactly one home and the table cannot drift
  from the files it points at. Compressing it returned ~100 tokens of body budget, which
  is what paid for two new rows: the body sits at 489 lines / ~4883 tokens against
  500 / 5000.
- README describes two skills and five references, and its trigger section covers the
  evals skill and the permission surface, not only the orchestrator and the wallet.

## [0.5.0] — 2026-08-12

### Added

- **A second skill: `agent-evals`** — how you know the thing built by
  `agent-orchestrator` actually behaves. There was no evaluation doctrine anywhere in
  this family; `grep -ril "llm-as-judge\|eval dataset\|regression fixture\|trace id"`
  across four plugins returned nothing.

  An agent's behaviour is not in its source — the code says what it is allowed to do,
  only a run says what it did — so the artifact under test is the execution record.
  Three primitives (run, trace, thread) crossed with three granularities (single-step,
  full-turn, multi-turn), each with its own fixture shape and its own precondition:
  step assertions need a stable architecture or they die at the next refactor; turn
  assertions cover trajectory **and** response **and** state change, because an agent
  that says it saved the preference and did not passes two axes out of three; thread
  scripts checkpoint after every turn and fail fast, or turn 3 derails and turns 4–10
  assert nothing while still reporting a result.

  Then the parts that decide whether any of it is trustworthy: the offline/online/ad-hoc
  timing axis and why offline is necessary and not sufficient; pass-fail rubrics with
  enumerated failure conditions instead of scalar scores that name no fix; code checks
  before model judges; judging the trajectory, not just the answer; **calibrating a judge
  against human labels before trusting it**, because an uncalibrated judge is an opinion
  with a number attached; the classes of output no general judge can grade; a corpus
  grown from production failures where every fixed failure stays a fixture permanently;
  annotation queues with the two reviewer roles kept apart; and simulated users made
  deliberately worse so offline results predict production.

  Body 214 lines / ~2500 tokens; description 911/1024 with paired RU triggers.

### Changed

- **Both installers iterate over `skills/` instead of naming one skill.** `install.sh`
  and `bin/agent-stack.js` each hardcoded `agent-orchestrator`, so a second skill would
  have shipped in the package and reached nobody. Verified by running both against a
  clean `HOME` and listing what arrived. The CI smoke test now asserts both skills.
- README and both manifests describe two skills; the marketplace entry's description is
  the manifest's, rather than a second one drifting beside it.

## [0.4.0] — 2026-08-12

### Added

- **`references/context-engineering.md`** — what the loop gives up when the window
  runs out, which the skill named a threshold for and never answered. The five-rung
  compaction ladder, cheapest first, with a re-measure between rungs so a small
  overage never buys a model call; the rung that exists only for the case where the
  compaction request itself does not fit; the **tool-pair invariant** — one boundary
  finder used by every rung, because a truncation that orphans a `tool_use` fails the
  *next* request with a 400 in the middle of a task; **typed carryover blocks** copied
  across the boundary rather than summarized, since a summarizer keeps the discussion
  and drops the state, including the flag that said not to write; **tool-output
  offload** to a file with the path left in context, because trimming history cannot
  save a window one result already filled; token estimation and the direction it errs;
  the compaction circuit breaker; sub-agent context isolation; the filesystem as
  context; and how to pick constants for your own window.

  Ladder structure and the attachment taxonomy are adapted from
  [HKUDS/OpenHarness](https://github.com/HKUDS/OpenHarness) (MIT),
  `services/compact/__init__.py` and `services/tool_outputs.py`. The constants are
  deliberately ours — and deliberately absent, with anchors for choosing them, because
  a threshold copied without its window is a number nobody can defend.

### Changed

- **§12 Context Engineering** in the body: five traps an agent cannot know to look up,
  because it does not know they exist. **§7 gains Layer 0 — carryover state**, the one
  memory layer whose survival is deterministic rather than a model's choice. §2 gains
  the iteration refund. Body lands at 486 lines / ~4985 tokens against the 500 / 5000
  budget — every insertion was cut twice to fit, and the depth is in the reference
  where it belongs.

## [0.3.0] — 2026-08-12

### Changed

- **The description now opens with `Use when …` and carries paired Russian triggers.**
  That has been the family canon since `super-ux` v0.20.0; this repository was created
  after it and never adopted it, so the skill did not match a request written in
  Russian — and a skill that does not match is a skill that is not there. 923/1024
  chars, inside the 970 working limit that v0.2.0 had already brought it under.

## [0.2.0] — 2026-08-11

### Changed

- **The body went 604 lines / 5361 tokens to 459 / 4146** — the caps are 500
  and 5000, and it was the only skill in the family over both. Measured with
  `cl100k`.

  Sections 6 (provider routing) and 7 (memory layers) were carrying depth that
  `references/llm-proxy-billing.md` and `references/patterns.md` already hold —
  fallback chains and retry/backoff in the first, confidence management,
  extraction heuristics, fuzzy deduplication and conflict resolution in the
  second. The body keeps the shape of each (the four-layer table, the router's
  contract) plus the traps, and points at the depth.

  The traps stay inline because an agent cannot know to open a file about a
  trap it does not know exists: a retry loop and a fallback chain **multiply**,
  a health check that only runs on failure never recovers, model selection has
  three levels and a silent precedence bug bills a cheap model at a premium
  rate, and every memory layer competes for one context window — give layer 1 a
  floor or old generalities crowd out what the user said a minute ago.

- `references/patterns.md` gains the `## Contents` list the canon requires of a
  reference over 100 lines: a partial read is what agents actually do, and
  without the list it returns an arbitrary slice.

- The description trimmed 975 → 937 chars, inside the 970 headroom, by dropping
  two trigger phrases already covered by their neighbours.

## [0.1.0] — 2026-08-06

First release. The skill is a port: it was written and used inside Cursor
against a production multi-agent system, and this repository is where it
becomes installable, versioned and checked.

### Added

- **`agent-orchestrator` skill** (618 lines) — the orchestrator pattern with a
  shared context object and a sub-agent protocol; a tool-calling loop with
  in-loop trimming, wrap-up injection at ~70% of the window and a max-iteration
  guard that still composes a partial answer; meta-tools that delegate rather
  than execute; sub-agent retry split into retryable and fatal; a multi-stage
  pipeline with complexity detection, human-in-the-loop checkpoints and resume;
  multi-provider routing with fallback, exponential backoff and health checks;
  a four-layer memory system (chat history, working memory, long-term learnings,
  insights) with confidence lifecycles, fuzzy dedup, conflict resolution and
  decay; context budget allocation; self-learning feedback loops.
- **`references/patterns.md`** (351 lines) — the data models and algorithms
  behind the above: message and result protocols, pipeline models, the SQL
  validation loop, context-window sizes and token estimation, learning
  extraction heuristics, confidence management, the fuzzy-dedup and
  conflict-resolution patterns, cross-resource transfer, and a suggestion engine
  that costs no LLM calls.
- **`references/llm-proxy-billing.md`** (255 lines) — the wallet side of
  reselling LLM access, generalized from an OpenRouter Management API
  integration: tiered balances and the single boundary where markup applies,
  two-phase commit against a provider API with compensating transactions,
  transaction-scoped advisory locking, optimistic concurrency for reclaims,
  spend-delta polling and the three cases it must distinguish, budget/loop/
  auto-pause guardrails converging on one pause function with per-cause
  timestamps, per-tenant key lifecycle and healing, the refund waterfall, and
  model routing precedence.
- Structural validator (`test/validate.py`) enforcing one version across four
  files, Agent Skills front-matter limits, and reference links in **both**
  directions — the source this skill came from shipped a `reference.md` that
  nothing referenced, and that is now a failing check.
- Installer CLI, `install.sh`, Cursor rule channel, plugin + marketplace
  manifests, CI with negative self-tests.

### Notes

The `references/patterns.md` file was `reference.md` in the source and was
renamed on the way in: it is loaded by name from `SKILL.md`, and the validator
now requires that link to resolve.
