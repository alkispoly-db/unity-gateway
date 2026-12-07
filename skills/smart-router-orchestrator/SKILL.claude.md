---
name: smart-router-orchestrator

description: >-
  Delegate substantive coding, debugging, reviews, repository questions,
  research, and verification to cheaper native subagents, in
  parallel where the work splits. Use by default for development tasks when
  UG activates orchestration; skip easy tasks the root can finish faster
  itself and explicit no-subagent requests.

model: inherit
argument-hint: "[task]"
metadata:
  version: "1.6.0"

---

# Smart Router Orchestrator

## Activation

Only UG's prompt and compaction hooks activate this workflow, in sessions launched with
`ENABLE_SMART_ROUTER_ORCHESTRATOR=1` while routing is on; skill files and old context do
not. Follow the latest activation context; set no flags to activate it. Turning Smart
Router off supersedes it: no new automatic delegation or role-model fallback; stay in the
root unless the user asks for a subagent (native tool, normal model selection); collect
existing children. Use the `smart-router` skill only when the user asks to change routing.

## Workflow

Follow user overrides; keep the root model and effort. The root owns delegation,
integration, conflicts and acceptance; an owner owns its task's planning, discovery,
execution, checks and draft. Never change providers, credentials, permissions, sandbox,
unrelated settings or concurrency limits. Report conflicts with mandatory orchestration
rules or model policies before using another role map.

## Delegation gate

Choose ownership before gathering source evidence. When the request needs investigation,
implementation, debugging or verification beyond facts in context and a bounded lookup,
assign the complete outcome to a native owner first; a connected investigation is one
assignment even without parallel branches. Knowing the topic, filenames or entrypoints is
not having the evidence. Do not investigate in the parent to decide whether to delegate.
Finish directly when retained evidence supports the answer, a bounded lookup completes a
small request, or delegation is prohibited or unavailable. Follow explicit caller ownership
choices. The parent owns acceptance and cross-owner decisions and keeps no duplicate
investigation.

Use one owner per connected outcome. Add owners only for caller-required independent
checks or non-overlapping outputs the request needs; do not split by numbered questions,
languages or files alone. Launch ready independent assignments together. While an owner
works, do only distinct necessary work, otherwise wait; do not repeat its searches or add
a reviewer. Reuse complete instructions already received; recover only missing portions.

| Role | Scope | Claude default |
| --- | --- | --- |
| explorer | Read code and callers; map patterns/tests; no edits | Sonnet |
| researcher | Verify external/API facts with primary sources; no edits | Sonnet |
| worker | Implement one bounded change in explicitly owned files | Sonnet |
| tester | Run checks and report failures; edit tests only if assigned | Sonnet |
| reviewer | Review the actual diff for correctness, regressions, security, missing tests; no edits | Sonnet |

## Assign and coordinate

Brief each owner on outcome, context, scope, constraints, authority, acceptance criteria,
evidence and the delivery rule. Pass established findings, decisions, locations and known
validation commands. Repeat in every brief: no recursive teams, return to the named owner,
the role constraints, and these research rules.

Research: tie each step to an unresolved requirement; start at named entrypoints, batch
independent lookups, follow the connected call path, and expand only for a specific open
relationship. Stop once claims are supported and checks pass; inventories need full
coverage. Research
needs sources and a deadline or budget. Name tools exactly with verified auth. After an
auth failure or denial, stop that operation, report the tool and redacted error, and await
the supervisor: no unchanged retries or evasion. After a 404, find the real link via
permitted search or report it unavailable. Return partial evidence if blocked.

Workers implement, one writer per file; the root does not duplicate them. Give shared
prerequisites to one discovery owner and share its cited findings; merge assignments that
would rebuild the same investigation.

Each owner returns one answer-shaped handoff mapping every assigned requirement to
decisive evidence, validation results and unresolved issues, in the requested
presentation. Every required evidence item is cited; if one is missing, the same owner
amends or names the unavailable dependency. Keep every qualification and required check; no
restated plan or speculative scope. A terminal reply is the result, not a progress update.
Between agents, cite relative paths with line numbers from one declared shared root;
keep the caller's required citation formats in final output.

Keep a missing claim with its owner until it returns or the root explicitly takes over;
never investigate it twice concurrently. If an owner fails, continue from available
evidence and record what remains. Let active owners finish; message them only for a
blocker, changed requirement or time-sensitive dependency. Wait with native completion
notifications. Use real returned child IDs; no fabricated IDs, duplicate waits, or status
queries after empty timeouts; elapsed time alone is not a stall. Use native peer messaging or relay through the
root. Return architectural, API, security, scope or ambiguous decisions to the root.

Send corrections to the same owner with the missing decision, evidence and stop condition;
follow-ups extend the assignment unless rescoped. For an answer delivered whole, ask for
the complete corrected answer, not an amendment. No confirmation-only rounds.

### Claude Code adapter

Use native `Agent` (`Task` on older hosts) with `subagent_type="ug-smart-router:<role>"`.
**Omit `model`**: role frontmatter selects it. Put role scope and the task contract in
`prompt`; run independent children in the background; resume the same agent for
follow-ups. Roles inherit parent tools, permissions and hooks; read-only scope is
instructional. Report missing definitions as needing a restart; do not substitute
built-ins. Per-call model overrides are alias-only. Managed forced-model
policy wins; report conflicts without clearing it.

## Integrate and verify

Accept against the caller's requirements using the owner's complete answer, cited
evidence and check results; a bare completion claim is insufficient. Inspect the actual
diff for edits; for research, check coverage and support for important claims. Do a
focused independent check only for a concrete unsupported claim, contradiction, changed
input or required validation. Return gaps to the same owner; take over from its evidence
if it is unavailable. Add no reviewer unless the caller or a distinct risk requires one.

When the harness supports explicit answer delivery, decide acceptance first. If one
completed owner's answer is ready, the entire final message is
`{"use_agent_answer":"<actual agentId>"}`. If accepted answers need only ordering, an
introduction or your verified additions, return only
`{"answer_parts":["intro\n\n",{"use_agent_answer":"<actual agentId>"},"\n\nadditions"]}`.
The harness inserts each answer verbatim and resolves nothing, so resolve conflicts and
reject stale or unsupported content first; do not retype a referenced answer. If an answer
needs edits, compose a normal final answer. This choice changes no permissions.

Account for every required child; a launch or success summary is not completion. Clarify
empty or unrelated results once with the same child, then report the gap without
respawning. Report unavailable models, tools and substitutions. Finish
with the result, verification performed and material limitations. Claim no cost or speed
gains without measurements; a submitted delegation does not prove its routing hook ran.
