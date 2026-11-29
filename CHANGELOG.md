---
id: CHANGELOG-001
title: Changelog
version: 0.10.4
status: Living document
owner: Nischay
depends_on: []
last_updated: 2026-11-30
---

# Changelog

All notable changes to AI-OS. Semantic versioning (no date-based versions). The newest entry here **is** the repo version (DECISION-004).

## [0.10.4] - 2026-11-30

### Added
- DECISION-022: 3D and long-form videos use KayKit characters or Roblox videos; KayKit is the only cast for new code-rendered episodes.

## [0.10.3] - 2026-11-30

### Changed
- `reference/side-hustle-evaluation.md` (REF-HUSTLE-001): verdict row added for AI-assisted digital downloads on Etsy from India, rejected as a first move with reopen conditions.

## [0.10.2] - 2026-11-26

### Added
- DECISION-021: the next 3D game is built in three.js; the Godot track is shelved and DECISION-003 is marked superseded for 3D.

### Changed
- `reference/claude-code-guide.md`: plugin table and "configured today" MCP list match the 2026-11-26 cleanup; new note that the desktop app keeps its own MCP list.
- `reference/tool-evaluations.md`: EVAL-008 and EVAL-010 record what was removed on 2026-11-26 and why.

## [0.10.1] - 2026-11-18

### Changed
- `reference/side-hustle-evaluation.md` (REF-HUSTLE-001): two verdict rows added, print on demand on Etsy from India and AI colouring books on Amazon KDP, both rejected with reopen conditions.

## [0.10.0] - 2026-11-16

### Added
- `reference/side-hustle-evaluation.md` (REF-HUSTLE-001) — verdicts with reopen conditions for six AI-assisted side businesses (clipping, AI UGC, indie games, AI Shorts, Instagram + YouTube distribution, AI trading), the options outside that list worth testing, a seven-step method for judging the next idea, and dated platform facts. Evaluations only; nothing logged as a decision.

### Changed
- `README.md` structure tree lists the new reference file and the two playbooks that now exist.

## [0.9.1] - 2026-11-16

### Added
- EVAL-011 in `reference/tool-evaluations.md` — brag adopted after making the Maze Rush launch video, including the no-install render route (Remotion from the channel studio via a `node_modules` junction, game source imported directly); OpenJarvis and OmniRoute not adopted, the game-dev skills pack deferred to SWAPPED v2.

### Changed
- `reference/claude-code-guide.md` (REF-CCODE-001) §4: `brag` added to the installed-plugins table.

## [0.9.0] - 2026-11-13

### Added — Claude Code plugins, skills and MCP servers (trial)
- EVAL-010 in `reference/tool-evaluations.md` — nine tools installed from a social-media shortlist (claude-code-setup, taste-skill, web-design-guidelines, pixelfx, Ponytail, youtube-agent, blender-skills, Godot MCP, SkillSpector), with scopes, the pre-install scan results, the rejected list, removal commands and a 2026-12-13 review date. Recorded as a departure from the EVAL-009 standing rule.

### Changed
- `reference/claude-code-guide.md` (REF-CCODE-001): §4 gains a Plugins subsection (what is installed, at which scope, how to run the CLI through `npx` on this machine, scan-before-install); §8 lists the MCP servers configured today and where each lives.

## [0.8.1] - 2026-10-19

### Changed
- `playbooks/ship-web-game-to-portals-and-android.md` (PLAY-PORTAL-001) §3b: R8 enabled as the isolated follow-up DECISION-020 deferred (results, the Cordova `config.xml` keep, mapping bundled in the AAB); web-only `public/` folders bloating the app; a CI emulator release gate driven over the WebView's DevTools socket, with its three runner traps (disk, Play services restarts killing the app, logcat buffer); AdMob plugin lessons (no ProGuard rules but R8-safe, rewarded promise never settles on early close, kill switch tested via CDP interception).

## [0.8.0] - 2026-08-22

### Added — Play Store release pipeline (Maze Rush signed AAB)
- DECISION-020 in `reference/decisions-log.md` — CI-built signed AAB from a secret-held upload keystore, Play App Signing, hard-fail on unsigned release builds, R8 deferred to a post-launch isolated experiment, artifact-level signature verification.

### Changed
- `playbooks/ship-web-game-to-portals-and-android.md` (PLAY-PORTAL-001): §3 gains two WebView traps (dead `target="_blank"` anchors — external links need the Capacitor Browser plugin; backup rules must exclude `app_webview`); new §3b "Store release (Play)" covering the signing pipeline, the three-fingerprint assetlinks requirement, the PowerShell CRLF-in-secrets trap, the Play Console hidden-Continue verification modal, and offline retry queues for self-hosted error beacons.

## [0.7.1] - 2026-08-18

### Added
- EVAL-009 in `reference/tool-evaluations.md` — the ECC agent-harness bundle (285 skills / 68 agents / hook set) evaluated and **not** adopted wholesale: standing context cost and hooks on every tool call invert PRINCIPLE-006, its multi-model council needs a paid OpenAI dependency (fails step 1), and its session/review/context skills duplicate DECISION-018's checkpoint hook and Claude Code built-ins. One pattern was adapted into a local `critique-packet` skill. New standing rule: harness bundles get mined for patterns, never installed wholesale.

## [0.7.0] - 2026-08-18

### Added — distribution push (Maze Rush → portals + Android) and session hygiene
- DECISION-014 (one codebase, build-time platform adapters; wire protocol never carries cosmetic state), DECISION-015 (competitive runs validated by server-side input replay against the shared seed), DECISION-016 (Android via Capacitor WebView wrapper, with the four WebView traps that cost real debugging time), DECISION-017 (first-party analytics over any third-party SDK), DECISION-018 (session hygiene — checkpoint handoffs over long-lived sessions), DECISION-019 (two-vendor AI critique, adjudicated then re-tested against users) in `reference/decisions-log.md`
- `playbooks/ship-web-game-to-portals-and-android.md` (PLAY-PORTAL-001) — second earned playbook, covering the portal seam, uploader constraints, WebView traps, analytics minimums, and mobile-web traps invisible on desktop

### Changed
- `reference/claude-code-guide.md` §3: measured finding that session *length* is the dominant token cost and `/compact` alone does not fix it — one session open 2026-08-11 → 08-18 was ~60% of a week's usage. New rule: one session per workstream, not per project.
- `reference/claude-code-guide.md` §5: AI-OS no longer ships zero hooks — first earned hook documented (user scope), with the `UserPromptSubmit` output schema and the warn-on-band-crossing pattern.
- `PHASES.md`: distribution interlude added; Phase 5 still half-fired (game shipped and distributed, no daily-use app yet).

## [0.6.2] - 2026-08-05

### Added — On Record (third project) decision set
- DECISION-009 (product concept, name and positioning — "On Record", evidence-and-proof framing over skill-growth framing; DevOx Records rejected on Devoxx brand collision), DECISION-010 (Next.js 15 + Neon + Prisma; Vercel Hobby is pre-revenue only — its non-commercial terms name "processing payment" as commercial use, so hosting is revisited at first paying customer), DECISION-011 (OAuth-first ingestion with local CLI as enterprise fallback, never as onboarding), DECISION-012 (growth shown as evidence-backed trajectories, never proficiency scores), DECISION-013 (seasonal one-time pricing; subscription and B2B both rejected) in `reference/decisions-log.md`

## [0.6.1] - 2026-08-02

### Changed
- `playbooks/ship-cf-workers-multiplayer.md`: custom-domain deploy step added (earned wiring maze.tinygridlabs.com — bought via Cloudflare Registrar, at-cost, card-only/no-UPI; `custom_domain` route silently disables workers.dev unless `workers_dev: true` is explicit)

## [0.6.0] - 2026-08-02

### Added — First real project shipped through AI-OS (Maze Rush)
- `playbooks/ship-cf-workers-multiplayer.md` (PLAY-CFSHIP-001) — the first earned playbook: hygiene checklist, resilience baseline, local multiplayer test protocol, deploy notes
- DECISION-005 (client-side fog mask), DECISION-006 (growing-tree + braid + farthest-pair maze generation), DECISION-007 (defer DO hibernation refactor), DECISION-008 (MIT license + portal-first monetization) in `reference/decisions-log.md`

### Changed
- `PHASES.md`: Phase 5's "one app has shipped" trigger is now half-met — Maze Rush shipped 2026-08-02 (game track; the Godot track remains open)

## [0.5.0] - 2026-08-02

### Added — Hardening & Claude Code integration
- `scripts/validate.mjs` — zero-dependency convention validator (frontmatter, ID uniqueness, cross-reference integrity, version consistency, path existence, decision format)
- `.github/workflows/validate.yml` — validator runs on every push/PR
- `reference/claude-code-guide.md` (REF-CCODE-001) — session continuity, memory, token management, skills/hooks/subagents, headless mode
- `.claude/settings.json`, `.claude/rules/templates.md`, `.claude/skills/log-decision/` — repo is now Claude Code-native, not just chat-paste
- `prompts/new-project-kickoff.md` (PROMPT-001), `prompts/log-a-decision.md` (PROMPT-002)
- DECISION-004 (version semantics) in `reference/decisions-log.md`

### Changed
- `ROADMAP.md` rewritten to record what actually shipped in v0.2–0.4 (old draft predicted different milestones)
- `README.md` structure tree and usage model updated (Claude Code primary, chat-paste fallback)
- `SYSTEM.md`: versioning-semantics section; loadout table now includes `reference/decisions-log.md` and a Claude Code row
- `CLAUDE.md`: Claude Code session protocol added
- `profiles/learning.yaml`: engine choice moved to currently-learning (settled per DECISION-003); asset-gen/MCP marked deferred with pointers
- `profiles/platforms.yaml`: `steam.enabled` false (deferred — encoding matches `apple_ios`)
- Frontmatter + IDs added to `CHANGELOG.md`, `reference/*`, `templates/*/README.md`; tool evaluations got citable `EVAL-00n` IDs
- Templates modernized: Tailwind v4 (CSS-first), reproducible Expo command + React Navigation install, Godot version-pin note, boot-string parity fix
- `PRINCIPLES.md`: PRINCIPLE-009 clarified (minimal-but-working ≠ placeholder)

### Removed
- `version:` key from `configs/os-config.yaml` (repo version lives in CHANGELOG only — DECISION-004)
- `templates/web-nextjs-starter/tailwind.config.ts` (obsolete under Tailwind v4)

## [0.4.0] - 2026-07-24

### Added — Phase 4: Game-dev scaffold
- `templates/game-godot-starter/` upgraded to a real, boot-able Godot 4 project (`project.godot`, `scenes/main.tscn`, `scripts/main.gd`)
- Repo-level `.gitignore` for Godot/Node build artifacts

### Notes
- `game_dev` skill level remains `None` in `profiles/skills.yaml` — this scaffold proves the pipeline boots, it isn't "having built a game." That distinction stays until real mechanics exist.
- Phase 5 (v1.0.0 consolidation) is blocked on a real shipped app + game — see `PHASES.md` for why it can't be pre-built.

## [0.3.0] - 2026-07-24

### Added — Phase 3: AI tool ecosystem evaluation
- `reference/tool-evaluations.md` — NotebookLM, Google Flow, Kling AI, Higgsfield AI, Runway ML, Luma Dream Machine, Seedance evaluated against `DECISION_FRAMEWORK.md`

### Outcome
- NotebookLM adopted for research use (real free tier)
- All AI video-gen tools rejected as standing subscriptions (watermarked/testing-only free tiers, expensive and volatile paid tiers) — standing rule set: pay per-clip via cheapest aggregator only when a shipped project needs a real asset
- MCP dev-flow ecosystem (GitHub/Figma) deferred — no current task requires it

## [0.2.0] - 2026-07-24

### Added — Phase 2: Cross-domain foundations
- `reference/decisions-log.md` with DECISION-001 (web stack), DECISION-002 (app stack), DECISION-003 (game engine: Godot 4)
- `templates/web-nextjs-starter/` — Next.js + TypeScript + Tailwind scaffold
- `templates/app-expo-rn-starter/` — Expo + TypeScript + RTK Query scaffold
- `templates/game-godot-starter/` — structure guide (not a code scaffold — see PRINCIPLE-009)

### Notes
- Web and app stacks were logged retroactively since they were already proven via real work (FlyCT). Game engine was decided fresh through `DECISION_FRAMEWORK.md`.
- `playbooks/` remains empty by design — populated the first time a project from these templates actually ships.

## [0.1.0] - 2026-07-24

### Added — Phase 1: Core + Intelligence foundation
- `README.md`, `MISSION.md`, `PRINCIPLES.md`, `DECISION_FRAMEWORK.md`, `SYSTEM.md`, `docs/Architecture.md`
- `CLAUDE.md` — Claude operating manual
- `profiles/developer.yaml`, `profiles/skills.yaml`, `profiles/learning.yaml`, `profiles/platforms.yaml`
- `configs/os-config.yaml`
- `LICENSE` (MIT)
- `PHASES.md` — phase map and what's next
- Folder scaffold: `playbooks/`, `templates/`, `workflows/`, `reference/`, `assets/`, `prompts/` (empty, intentionally — see `docs/Architecture.md`)

### Established
- Three-layer model: Core / Intelligence / Knowledge
- Free-first, evidence-based decision framework
- ID-based cross-referencing convention for all docs
- Context-loading rules (load only what a task needs)
