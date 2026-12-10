---
title: 'Pengguna memasang skill dari marketplace Claude'
type: feature
ticket: '15'
created: '2026-12-10'
status: ready-for-dev
baseline_revision: '0b70d2f096c42fa32624853ff60e379b424b03d0'
route: full
route_source: auto
risk: medium
review: ''
review_source: ''
lenses_ran: []
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-lumynoid/architecture-lumynoid/architecture-lumynoid.md'
  - '{project-root}/_bmad-output/initiative-lumynoid/tickets/epic-skill-pihak-ketiga/tickets/story-pengguna-meminta-agent-memasang-skill-dari-chat-plan.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** A Claude plugin marketplace repo (`.claude-plugin/marketplace.json`) cannot be used. Its skills sit inside plugins, sometimes in other repos, and only a direct folder link installs today.

**Approach:** Add a model tool, `skill_marketplace(locator, plugin?)`. It reads the marketplace at a pinned commit and lists, per plugin, the skills Claude Code would load (AD-21). Each skill gets an id. `skill_install_plan` accepts that id, resolves it to a GitHub folder pinned to a commit, and stages a plan that also records the plugin and its skipped parts. The existing `skill_install` card shows them.

## Boundaries & Constraints

**Always:**
- **Marketplace locator.** A GitHub repo link, or a `/tree/<ref>` link with no path. The ref is resolved to a commit SHA, and `marketplace.json` is read at that commit.
- **Plugin sources:**
  - relative path (`./x`, `.`/`./`, or a bare name under `metadata.pluginRoot`): same repo, same commit;
  - `{"source":"github","repo","ref"?,"sha"?}`: that repo, pinned to `sha`, else `ref`, else the default branch;
  - `{"source":"git-subdir","url","path","ref"?,"sha"?}` whose url is `owner/repo`, `https://github.com/o/r`, `https://github.com/o/r.git` or `git@github.com:o/r.git`: that repo's subfolder.
  - Any other source (`url`, `npm`, `archive`, `command`, a non-GitHub git host) lists the plugin with the reason "source not supported" and no skills.
- **Skills of a plugin (AD-21):**
  - When the source is the marketplace root (`.`/`./`) and the entry has `skills`, exactly those paths.
  - Otherwise, the default `skills/<name>/SKILL.md`, plus the `skills` paths in `.claude-plugin/plugin.json`, plus the entry's `skills`. Each path is a folder holding `<name>/SKILL.md` folders, or one folder holding `SKILL.md`.
  - A `SKILL.md` at the plugin root counts only when there is no `skills/` folder and no `skills` key.
  - With `strict: false`, a plugin.json, and components declared in the entry, the plugin is listed with the reason "conflicting manifests".
- **Paths.** Component paths must start with `./` (or be `.`). Paths with `..`, or that leave the plugin root, are ignored with a reason.
- **Rejections with a reason (no list, no plan):** no `marketplace.json`; JSON that does not parse; no `plugins` array. A plugin with no skills is listed with the reason "no skills".
- **Card.** It shows the plugin and marketplace names. It names the parts present in that plugin that are skipped (commands, agents, hooks, MCP servers, LSP servers, output styles): from the default folders and files, and from manifest or entry keys. When there are none, the field is absent.
- **Planning re-runs discovery.** `skill_install_plan` on an id re-reads the marketplace at the id's commit and re-derives that plugin's skill set with the same function the listing uses. An unknown plugin is PLUGIN_NOT_FOUND. A folder outside the set is SKILL_NOT_FOUND.
- **Risk.** `skill_marketplace` uses the 6.14 scope rule. It is READ_ONLY only when the locator is in the task scope; otherwise it is EGRESS with its host. Listed ids join the scope, so a pick in the same task plans READ_ONLY. A pick in a later message plans EGRESS (`github.com`), as decided in 6.14.
- Downloads reuse the 6.14 fetch, redirect, tree, blob-hash and `SkillFolder` checks. Marketplace and plugin text is data (AD-8).

**Never:**
- Nothing outside a skill folder is installed. No hooks, commands, MCP servers, agents or plugin bins run, and nothing is stored.
- No new install path. The install still goes `skill_install_plan`, then the `skill_install` card.
- No Skills-screen UI. Links come through chat (6.13 decision).
- No non-GitHub hosts, no token, no `git` binary.

**Decisions (owner, 2026-12-10):**
- The plan stays whole (about 2,100 tokens).
- An Opus subagent builds it; omp `openai-codex/gpt-6.2-sol` (high) reviews it.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Two plugins | Fixture: plugin A `./plugins/a`, plugin B `github` repo X | Both plugins listed with their skills and ids | — |
| Pick and install | id of B's skill, then `skill_install` | Plan source is repo X's tree URL at its commit. The card shows plugin B, the marketplace, and B's skipped parts. Approve installs. | — |
| Root plugin | `source "./"`, `strict:false`, `skills:[./skills/x]` | Only `x` is listed | — |
| Broken JSON | `marketplace.json` does not parse | "marketplace.json is not valid" | No list |
| No marketplace | Repo has no `.claude-plugin/marketplace.json` | "no Claude marketplace in this repository" | No list |
| No skills | Plugin has only `commands/` | Plugin listed with reason "no skills" | — |
| Unsupported | `npm` or `url` source | Plugin listed with reason "source not supported" | — |
| Escaping path | `skills: ["../x"]` | Path ignored with reason | — |
| Untyped link | The model invents a marketplace link | EGRESS card with host | — |
| Later pick | Id picked in a new message | EGRESS plan card (`github.com`), then the install card | — |
| Forged id | `marketplace:o/r@sha/p/<folder not in p's skill set>` | Rejected SKILL_NOT_FOUND | No plan |

</frozen-after-approval>

## Code Map

- `app/.../app/skill/SkillSources.kt`:
  - Add `marketplace(locator, plugin?)` and a `SkillLocator.MarketplaceSkill` id.
  - Reuse `GitHubRepo.commit/commitAndPath/tree/folder/raw` and `fetch`.
  - Reading `marketplace.json`/`plugin.json` is a `raw` fetch checked against the tree blob (1 MiB cap).
  - An external plugin costs commit + tree API calls (anonymous limit 60/h), so expand at most 8 external repos per call. List the rest unexpanded with "call again with plugin=<name>".
- `app/.../app/skill/SkillSourceTools.kt` -- new `MarketplaceTool` (`skill_marketplace`, args `locator` + optional `plugin`, so `SourceTool` needs a second optional argument or its own schema). `PlanTool` maps a marketplace id and passes the origin to `stage`. Extend `rejectionText`. Output lists plugins → skills (id, name, description) plus per-plugin reasons, capped at 200 skills.
- `core/.../core/SkillCatalog.kt` (:294-348) -- `SkillInstallPlan` gains `plugin: SkillPluginOrigin?` (marketplace name, plugin name, skipped parts). `SkillPlanPort.stage` gains `plugin: SkillPluginOrigin? = null`.
- `core/.../core/SkillFolder.kt:13` -- new rejections `MARKETPLACE_NOT_FOUND`, `MARKETPLACE_INVALID`, `PLUGIN_NOT_FOUND`.
- `core/.../core/SkillInstallTool.kt:94` -- `installDescription` adds `skillPlugin` and `skillSkippedParts`.
- `data/.../data/InstalledSkillStore.kt` (:107-235) -- `plan.json` keeps format 1 and adds an optional `plugin` object, read back strictly (bounded strings; drop the field when malformed).
- `app/.../app/web/WebTools.kt:51`, `LumynoidApp.kt:86` -- the new tool comes through `skillSources.tools(scope)`; no wiring change expected.
- `app/.../app/ToolCards.kt` (:87, :276, :304, :683-725), `CardFields.kt:73`, `res/values/strings.xml`, `skill/SkillDocuments.kt:48` -- title and icon for `skill_marketplace`, labels for the new fields, screen strings for the new rejections.
- `core/.../core/ContextAssembler.kt:203` -- the install line mentions `skill_marketplace` for marketplace links.
- `docs/context-extensions.md` -- Epic 6 section.

## Tasks & Acceptance

**Execution:**
- [ ] Core and data: the origin on the plan and port, the card fields, the rejections. Tests in `SkillInstallationTest` and `InstalledSkillStoreTest`, including a malformed `plugin` object.
- [ ] `SkillSources` marketplace resolver and `MarketplaceSkill` locator. `SkillSourceToolsTest` (fake transport) covers every matrix row, the `pluginRoot` bare name, `git-subdir`, the external expansion cap, and plugin.json `skills` as string and array.
- [ ] `MarketplaceTool`, cards, strings, context line.
- [ ] `SkillSourceConfirmationTest` (androidTest) -- a marketplace fixture. Main path: one message gives the link and the skill name. Assert both plugins' skills in the `skill_marketplace` row's rendered output preview (`ToolCards.kt:457`), then exactly one card (install) showing the skipped parts.
- [ ] Docs.

**Acceptance Criteria:**
- Given a plan staged from a marketplace id, when `skill_install` is approved, then the installed manifest digest equals the digest of a direct tree link to the same folder and commit.
- Given one user message with a marketplace link and a skill name, when the model lists the marketplace and plans that skill's id in the same task, then no card appears before the install card.

## Design Notes

Id form: `marketplace:<owner>/<repo>@<40-hex commit>/<plugin>/<skill>`, where `<skill>` is the skill folder's name. The `@` keeps it distinct from the skills.sh `<owner>/<repo>/<skillId>` form. Planning re-reads `marketplace.json` at that commit. That costs one tree API call (raw reads are checked against tree blobs), plus commit and tree calls for an external plugin. An external plugin's ref is resolved again at plan time, and the card shows the commit actually read.

The docs do not say what base path an entry's own `skills` paths use. This plan reads them as relative to the plugin root. That is unverified, and it does not matter for `anthropics/skills`, whose plugin root is the marketplace root. Skills with the same folder name inside one plugin: the first by path wins, and the others are listed with a reason.

Public check target: `anthropics/skills`. It has a root plugin with `strict:false` and an explicit `skills` list.

## Verification

**Commands:**
- `./gradlew :core:test :data:testDebugUnitTest :userland:testDebugUnitTest :app:testDebugUnitTest :scheduler:testDebugUnitTest :llm:test :app:checkDependencyPolicy` -- expected: green
- `./gradlew assembleDebug assembleDebugAndroidTest :userland:assembleDebugAndroidTest` -- expected: builds
- `python3 tools/userland/verify-apk.py app/build/outputs/apk/debug/*.apk` -- expected: pass

**Manual checks:**
- Phone check (install one skill from `anthropics/skills`), deferred to the end of Epic 6 as for 6.12–6.14.

## Implementation Notes

## Plan Change Log

## Review Triage Log
