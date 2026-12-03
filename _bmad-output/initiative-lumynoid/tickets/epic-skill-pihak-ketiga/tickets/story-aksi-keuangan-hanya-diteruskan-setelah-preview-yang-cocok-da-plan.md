---
title: 'Story 6.5 — Approve only the previewed financial action'
type: feature
ticket: 5
created: '2026-12-03'
status: built
baseline_revision: '375d606133ecaa0f23dbe60b8612f1105adc4a46'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The public CLI grant does not authorize an authenticated financial action. Passing an unpreviewed, modified, or replayed execute to a trusted adapter could move funds unexpectedly.

**Approach:** An app-owned policy for a pinned skill revision admits typed preview/execute commands to the authenticated lane. The runner requires a successful preview and a separate approval for the exact action; the app card shows asset, amount, destination, and network.

## Boundaries & Constraints

**Always:** Keep grants task-local and in memory, bound to the installed revision and exact action arguments. Preview can send data only after its own confirmation. Revalidate the action, active revision, and expiry before dispatch; consume the successful preview before attempting execution. Record the preview and action through the existing typed tool events.

**Never:** No public grant, selected file, tool output, or historical event can authorize an authenticated execute. No credential setup, real wallets, funds, or vendor integration. Leave the isolated public CLI lane and crash recovery intact.

## I/O & Edge-Case Matrix

| State or input | Expected behavior |
|---|---|
| No preview, failed preview, different task, changed action, untrusted revision, or public internet flag | Denied before a financial approval card; zero execute calls |
| Matching preview and pending card, decline, expiry, or process restart | Zero execute calls; old approval cannot be replayed |
| Matching preview and valid financial approval | Exactly one typed execute with the previewed values; repeated approval or execute cannot reuse the preview |
| Text resembling an approval or successful preview | No card or authorization from text |

</frozen-after-approval>

## Code Map

- `core/.../CliSkillRuntime.kt` — `SkillRunTool` is per task, lives in the retained approval continuation, revalidates installed archive digests, and is invoked only after runner approval. Keep the worker path separate.
- `core/.../TaskRunner.kt` — use the existing risk gate (`EGRESS` for preview, `FINANCIAL` for execute), audit, monotonic deadline, and interruption recovery; do not rehydrate grants.
- `app/.../skill/AndroidCliSkillRuntime.kt` and `SkillEgress.kt` — the trusted app supplies scoped operations; the isolated worker still only receives offline/public broker access.
- `app/.../ToolCards.kt` and `app/src/main/res/values/strings.xml` — render typed financial fields in the existing approval summary; keep generic cards and markdown behavior.

## Tasks & Acceptance

**Execution:**
- [x] `core/.../{FinancialSkill,CliSkillRuntime,TaskRunner}.kt` — route only app-bound financial commands, keep successful previews in the task, and consume the exact proof before execute.
- [x] `app/.../skill/AndroidCliSkillRuntime.kt`, `app/.../ToolCards.kt`, `app/src/main/res/values/strings.xml` — wire trusted policies and show separate preview/execute titles with the four values.
- [x] `core/.../SkillRunTest.kt` and Android approval-card instrumentation — exercise synthetic commands, restart, denial, replay, and the visible summary.

**Acceptance Criteria:**
- Given the approved fixture revision, when a user approves preview and then approves the matching execute, the trusted fixture records exactly that action once, and the app audit ties both calls to their distinct cards.
- Given an inactive or mismatched proof, when the model requests execution, no financial approval card or downstream operation is created.

## Implementation Notes

- `skill_run` routes a configured ID and exact archive digest to the app-owned policy, never to the public worker. Without a matching app policy, the reserved `contract-call` family is denied. A preview sends the typed action via its own EGRESS card; only a matching preview enables a FINANCIAL card.
- Matching proofs live only in the retained tool for the task. A new attempt replaces the success for the same action; an execute consumes it before dispatch. Historical audit events cannot restore it.

## Plan Change Log

## Review Triage Log

- Medium, fixed — a replacement installed during another approval could leave an obsolete revision eligible for a card. Check the active revision before issuing the financial card and again before dispatch.
- High, fixed — an audit write failure could lose a dispatched action's result. Reuse the same result event on audit retry without rerunning execute.
- Medium, fixed — unbound financial commands fell through to generic CLI approval. Reserve `contract-call` for app-owned policies and exercise the pinned synthetic policy through the real Android runtime in instrumentation, not in the shipped app.
- Medium, fixed — the Android fixture could miss miscorrelated audit events. Render via the production chat-row projector and check distinct approval/call IDs against the matching action log results.
- Medium, fixed — comparing requests only to each other missed swapped or missing fields. Check both cards, the exact expected request parameters, and the scoped synthetic header.
- Low, fixed — the fixture could time out on an unsupported ABI. Declare the arm64 runtime requirement; the targeted Redroid run executed the test without a skip.

## Verification

- `./gradlew :core:test --tests '*SkillRunTest' --tests '*TaskRunnerTest' :app:testDebugUnitTest --tests '*ToolCardsTest' --tests '*ActionLogTest' --tests '*SkillEgressTest' :app:assembleDebug :app:assembleDebugAndroidTest` — passed after review fixes: 17 skill runner, 60 task runner, 5 card, 18 action log, and 8 egress tests. Both APKs built.
- Redroid arm64/API 34, `SkillRuntimeUiTest#financialCardShowsTheExactActionAndGatesTheAuthenticatedRequest` — 1 passed after review fixes. Tapped both app cards, verified all four displayed and dispatched values, and correlated both authenticated mock results to their approved action-log entries. No live endpoints or credentials.
