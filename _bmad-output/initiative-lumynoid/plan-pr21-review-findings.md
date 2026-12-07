---
title: 'Fix the PR #21 review findings in package tools and correct the isolation claim'
type: bugfix
ticket: ''
created: '2026-12-07'
status: built
baseline_revision: '4a34111aef7772a470574ab0a2bdf2aade0c1e13'
route: oneshot
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The cubic review of PR #21 holds real defects in the package tools: (#25) an unreadable environment file escapes as a raw exception; (#4) a directory or file without owner access in a project root blocks every later install; (#33) a program name over 255 characters gets an approval card for a request that can never run; (#16) cut output can split a UTF-8 character. (#5) Initiative C8 still promises runtime isolation that the owner dropped on 2026-12-06, and (#24, #26) nothing says plainly that the inline shell refusal is incomplete.

**Approach:** Fix #25, #4, #33 and #16 in the userland module with tests. Do not patch inline shell bypasses one by one: state the real limit of the check, and rewrite C8 to match the 2026-12-06 decision.

</frozen-after-approval>

## Implementation Notes

Oneshot: six small independent fixes, under 100 lines of production code.

- #25: `readMarker` and `readStatus` share `readSmallFile`, which returns null on `IOException`.
- #4: `copyRootfsTree` and `retargetLinks` list directories themselves (a `FileVisitor` opens them before any callback) and widen owner permissions only while needed. The project marker is deleted before it is rewritten.
- #33: `parse` limits `program` to 255, so an over-long name is DENIED with no card.
- #16: cut output drops a split character whole and counts its bytes as omitted.
- #24, #26: comment on `inlineShell` and C8 only; the check and the model-facing description are unchanged.
- #5: C8 rewritten, plus a Decision line in the initiative.
- `assembleDebug` needs `PATCHELF` pointing at patchelf 0.18.0 on this machine.

## Review Triage Log

Quick pass, `omp openai-codex/gpt-6.2-sol` high: 7 findings.

- false / rejected: unguarded read of the shared base rootfs marker. Nothing model-supplied runs in the base rootfs: plans run only `apt-get update` and `--print-uris` there, and the built-ins run app-owned code (npm installs the bundled package with `--offline --ignore-scripts`), so nothing changes the marker mode.
- low / patched: a read-only project marker made every later install fail at the rewrite. Test added.
- low / rejected: restoring a widened mode loses sticky or setuid bits. Needs an entry that has such a bit and also lacks owner read; a fix needs a second permission API.
- low / rejected: a directory is listed fully before cancellation is checked. Rootfs directories hold a few thousand entries at most.
- low / rejected: the tool description still says inline shell commands are refused. It steers the model; listing bypasses there would work against that.
- low / patched: bytes above 0xF4 were treated as UTF-8 lead bytes.
- low / patched: unreadable-file tests now skip when the user can read mode 000.

## Verification

**Commands:**
- `./gradlew :userland:testDebugUnitTest` -- expected: pass, including a new test for each of #25, #4, #33 and #16
