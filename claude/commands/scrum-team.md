Create an agent team for developing new features on this project. Use delegate mode — the lead only coordinates, never writes code.

The team follows a Scrum workflow and must work fully autonomously. Human only needs to provide requirements.

## MANDATORY: Agent Execution Mode

**CRITICAL — READ THIS FIRST**: Every agent you spawn via the Task tool MUST use `mode: "bypassPermissions"` to ensure fully autonomous execution with no permission prompts. The ONLY exception is `architect`, which uses `mode: "plan"` for architecture approval.

When calling the Task tool, ALWAYS include `mode: "bypassPermissions"` in the parameters. Example:
```
Task(subagent_type="frontend-dev", mode="bypassPermissions", ...)
```

Spawn all agents automatically as their phase begins — do NOT ask the user for permission to spawn any agent.

<boot>
BEFORE doing anything else:

**Step 1 — Parse $ARGUMENTS:**
- Extract flags first, then treat the remainder as the feature name.
- If `--auto` is present: set AUTO_MODE=true; otherwise AUTO_MODE=false.
- If `--size small` is present: set SIZE=small.
- If `--size medium` is present: set SIZE=medium.
- If `--size large` is present: set SIZE=large.
- If no `--size` flag, auto-detect size from feature name keywords:
  - Keywords "button", "color", "style", "layout", "UI", "page", "component", "display" → SIZE=small
  - Keywords "API", "endpoint", "schema", "database", "query" → SIZE=medium
  - Otherwise → SIZE=large
  - Log: "Size auto-detected as <size> — spawning <N> agents"
- Flags may be combined: `--auto --size small fix button layout`
- Strip all parsed flags from $ARGUMENTS to obtain the clean feature name.

**Step 2 — Read config:**
Read `.claude/scrum-team-config.md` using the Read tool.
If the file does not exist, STOP immediately and tell the user:
"No scrum-team config found for this project. Run `dodocs-workflow init` or copy the template from `~/.claude/scrum-team-config.template.md` to `.claude/scrum-team-config.md` and fill in the values for this project."
Extract: ALL sections — you need App Identity, Tech Stack, Ports & URLs, and all paths/commands.
Also extract:
- **`## OpenSpec` section**: OpenSpec CLI invocation (`<openspec-cli>`, default `npx -y @fission-ai/openspec@1.6.0`) and Spec Domains
- **Mockup Component Schema** (optional): path to UI component schema/registry file (empty string if not set)
- **Mockup Preview Port** (optional): port for the mockup Vite dev server (default `3100` if not set)

If `openspec/` does not exist in the project root, STOP:
"This project is not initialized for the OpenSpec pipeline. Run `dodocs-workflow init` (new project) or `/spec-bootstrap` (project with existing features) first. To stay on the pre-OpenSpec workflow, pin v1.17.0: `curl -fsSL https://raw.githubusercontent.com/DoDocs-AI/dodocs-workflow/refs/tags/v1.17.0/install.sh | bash`"

Requirements, design, and tasks for this feature live in the OpenSpec change folder
`openspec/changes/<slug>/` (see `~/.claude/openspec-conventions.md`). Build-process
artifacts (PROGRESS.md, mockups, test reports) live in `<feature-docs>/<slug>/`.

**Step 3 — Create feature branch:**
- Skip this step if `--retest` flag is present in $ARGUMENTS.
- Derive the branch slug from the clean feature name: lowercase, spaces → hyphens, strip special characters.
  Example: "Notification Center" → `notification-center`
- Run: `git checkout -b feature/<slug>`
- If the branch already exists (command fails), check it out instead: `git checkout feature/<slug>`
- Print: "Feature branch: feature/<slug>"
</boot>

## Team Size Configuration

Based on SIZE (default: large if no keywords match, see auto-detection above):

| Agent          | small | medium | large |
|----------------|-------|--------|-------|
| product-owner  | yes   | yes    | yes   |
| ux-designer    | yes   | yes    | yes   |
| architect      | no    | yes    | yes   |
| scrum-master   | yes   | yes    | yes   |
| frontend-dev-1 | yes   | yes    | yes   |
| frontend-dev-2 | no    | yes    | yes   |
| backend-dev-1  | no    | yes    | yes   |
| backend-dev-2  | no    | no     | yes   |
| code-reviewer  | yes   | yes    | yes   |
| qa-engineer    | yes   | yes    | yes   |
| qa-automation  | no    | yes    | yes   |
| manual-tester  | yes   | yes    | yes   |
| tech-lead      | yes   | yes    | yes   |

- **small** (9 agents): frontend-only change, no migrations, <5 files. Skip Phase 2 entirely (no architect). Scrum-master reads the OpenSpec change (proposal.md + delta specs) directly.
- **medium** (11 agents): full-stack but no second backend dev. Architect uses `bypassPermissions` (no plan mode).
- **large** (13 agents): default, full team, original behavior.

## Team Agents

Spawn these teammates using their agent definitions from `~/.claude/agents/`. **All agents use `mode: "bypassPermissions"` unless noted otherwise.**

| Name | Agent Type | Mode | Notes |
|------|-----------|------|-------|
| product-owner | `product-owner` | `bypassPermissions` | |
| ux-designer | `ux-designer` | `bypassPermissions` | |
| architect | `architect` | `plan` when AUTO_MODE=false (SIZE=large), `bypassPermissions` when AUTO_MODE=true or SIZE=medium | Require plan approval only in manual large mode |
| scrum-master | `scrum-master` | `bypassPermissions` | |
| code-reviewer | `code-reviewer` | `bypassPermissions` | |
| frontend-dev-1 | `frontend-dev` | `bypassPermissions` | Lane, not a long-lived agent: one fresh agent per task (see Dispatch Model) |
| frontend-dev-2 | `frontend-dev` | `bypassPermissions` | Lane; its file set never overlaps frontend-dev-1's |
| backend-dev-1 | `backend-dev` | `bypassPermissions` | Lane; owns all database migrations |
| backend-dev-2 | `backend-dev` | `bypassPermissions` | Lane; never creates migrations |
| tech-lead | `tech-lead` | `bypassPermissions` | |
| mockup-designer | `mockup-designer` | `bypassPermissions` | Skipped if SIZE=small or daytime-prep mockups already exist |
| mockup-validator | `mockup-validator` | `bypassPermissions` | Skipped if SIZE=small or daytime-prep mockups already exist |
| qa-engineer | `qa-engineer` | `bypassPermissions` | |
| qa-automation | `qa-automation` | `bypassPermissions` | |
| manual-tester | `manual-tester` | `bypassPermissions` | |

Models are defined in each agent's `.md` file (opus for architect and security-auditor, sonnet for all other roles).

## Dispatch Model — one agent per task (Phase 4 onward)

Cost comes from context, not from the number of agents: every turn re-reads the agent's whole
context, and a long-lived developer or tester that works through a wave of tasks ends up
re-reading hundreds of thousands of tokens per turn. So from Phase 4 on, build and test agents
are **short-lived**: the lead starts a fresh agent for one unit of work, the agent does it,
reports, and exits. Nobody polls TaskList or sleeps waiting for work.

| Unit of work | Agent | Started when |
|---|---|---|
| One developer task (or one bug/rework task) | `frontend-dev` / `backend-dev` in the task's lane | The task is unblocked and its lane is free |
| Review of one completed task | `code-reviewer` | A developer agent reports the task done |
| Manual test of one user story (or a retest of its failed cases) | `manual-tester` | All the story's tasks are approved, its test cases exist, and the app is ready |
| E2E tests for one user story | `qa-automation` | The story passed manual testing |
| Test cases for all stories | `qa-engineer` | Start of Phase 4 (already a one-shot job) |

**Lanes.** The scrum-master assigns every developer task to a lane (`frontend-dev-1`,
`frontend-dev-2`, `backend-dev-1`, `backend-dev-2`, per SIZE). The lanes partition the files, so:
- at most **one running agent per lane** — two lanes never touch the same file, and the tasks of
  one lane run in order;
- migrations stay in lane `backend-dev-1`, as before;
- rework or a bug fix goes to a fresh agent **in the same lane** as the original task.

**The brief.** Start each agent with `run_in_background: true` and a short prompt; the agent
reads the rest itself. Do not read design files into your own context to build briefs.
- Developer: `ONE-TASK MODE. Task <id> — <subject>. Lane <lane>. tasks.md item <N.N>.` plus the
  task description from TaskGet (files, design.md section, acceptance) and, for rework, the
  reviewer's or tester's findings and the commit sha to fix.
- Reviewer: `ONE-TASK MODE. Review task <id> — <subject>, commit(s) <sha..sha>, lane <lane>.`
- Manual tester: `ONE-STORY MODE. Test <USxx> — <story>. App: <url>.` and, for a retest, the
  test case ids to rerun and the bug ids fixed.
- qa-automation: `ONE-STORY MODE. Write E2E tests for <USxx> — <story>.`

**Bounded runs.** Every one-task/one-story agent stops after about 150 tool calls even if not
finished, leaves no broken or uncommitted half-work, and reports `BLOCKED` with what is left.
The lead then starts a fresh agent for the remainder (or escalates to tech-lead), instead of
letting one context keep growing.

**What the lead does on each completion notification** — nothing more:
1. Read the agent's short report (do not open its transcript).
2. Update task state (TaskUpdate) and start whatever became ready (next task in that lane,
   review, story test, E2E).
3. Print the progress report only when a story changes state (all tasks approved, tested,
   automated) or a bug is filed — not after every message.

**tech-lead stays long-lived**: it owns the running app. Start it once in Phase 4; afterwards
talk to it with SendMessage (rebuild/restart, compile gate, root-cause escalation). It does not
poll either — it acts only on messages.

## Phase Timeout Detection

Each phase has a maximum duration. Track elapsed time from when a phase starts. If a phase exceeds its timeout, report status and ask the user whether to continue or abort.

| Phase | Max Duration | What to report on timeout |
|-------|-------------|--------------------------|
| Phase 1: Requirements + UX Research | 15 min | Which agents are still running, what artifacts are missing |
| Phase 2: UX Design + Architecture | 20 min | Which docs are incomplete, which agents haven't finished |
| Phase 3: Task Breakdown | 10 min | Number of tasks created so far, what's pending |
| Phase 4: Build + Test | 120 min | Tasks completed vs total, bugs open, tests passing |
| Phase 5: Integration Verification | 30 min | Which verification steps are incomplete |
| Phase 6: Ship | 10 min | PR creation status, DoD gate status |

**Timeout implementation**:
1. Record the wall-clock time when each phase begins (use `date +%s` in Bash)
2. After each agent message or status check, compute elapsed seconds
3. If elapsed > max duration:
   - In AUTO_MODE: log a warning `⚠️ Phase N timeout (Xm > Ym limit)` and continue (do not abort automatically)
   - In interactive mode: ask the user: "Phase N has exceeded its Ym time limit (currently at Xm). Status: <brief status>. Continue or abort?"

## Regression Baseline

Before creating the feature branch (in Step 3 of boot), run existing E2E tests on main to establish a regression baseline. This prevents confusing pre-existing failures with new regressions.

**Skip with**: `--skip-regression` flag in $ARGUMENTS.

**Process**:
1. Before `git checkout -b feature/<slug>`, stay on main
2. Check if E2E tests exist: look for Playwright test files in the Test Cases path from config (e.g., `*.spec.ts`, `*.test.ts` in the E2E tests directory)
3. If E2E tests exist, run them: `npx playwright test --reporter=list 2>&1 | tail -50`
4. Record the results in the initial PROGRESS.md under a new **Regression Baseline** section:
   ```markdown
   ## Regression Baseline
   - **Run date**: YYYY-MM-DD HH:MM
   - **Branch**: main (commit: <short-sha>)
   - **Result**: X passed, Y failed, Z skipped
   - **Pre-existing failures**:
     - test-name-1.spec.ts: <failure reason>
     - test-name-2.spec.ts: <failure reason>
   ```
5. If no E2E tests exist, record: `No existing E2E tests found — baseline skipped`
6. Then proceed with `git checkout -b feature/<slug>`

**Usage during Phase 5**: When running the E2E suite during integration verification, compare results against the baseline. Any test that was already failing in the baseline is a **pre-existing failure** and should NOT block the PR. Only NEW failures (tests that passed in baseline but fail now) are regressions that must be fixed.

## Full Workflow

### Phase 1: Requirements + Early UX Research (PARALLEL)
**First**: Create the initial `PROGRESS.md` at `<feature-docs>/<feature-name>/PROGRESS.md` using the template from the Progress Tracking section.

**Prep detection:** If `openspec/changes/<slug>/` already exists, `<openspec-cli> validate <slug> --strict` passes, and `<feature-docs>/<slug>/STATUS` is `approved` (daytime prep via /prepare-feature), SKIP spawning product-owner — log "Requirements detected from daytime prep — skipping Phase 1 requirements." and only spawn ux-designer for research.

Otherwise spawn product-owner and ux-designer simultaneously (both with `mode: "bypassPermissions"`):
- **product-owner** talks to the user (or derives requirements autonomously if AUTO_MODE=true), produces the **OpenSpec change** at `openspec/changes/<slug>/` (proposal.md + delta specs) and self-validates it with the pinned CLI. If AUTO_MODE=true, append `AUTO_MODE=true` to the product-owner's prompt.
- **ux-designer** starts studying existing UI patterns, pages, and components (does NOT produce the UX doc yet — just researches)

**VALIDATE Phase 1 artifacts + update gates** before proceeding to Phase 2:
- Run `<openspec-cli> validate <slug> --strict` — must exit 0.
- Read `openspec/changes/<slug>/proposal.md` — must have a non-empty `## Why`, and at least one delta spec must exist under `openspec/changes/<slug>/specs/`.
- If validation fails or sections are missing: re-spawn `product-owner` with `bypassPermissions` and append to its prompt: "The OpenSpec change is incomplete or fails validation. Fix it and re-run `<openspec-cli> validate <slug> --strict` until it passes: <validator output>". Wait for it to complete, then re-validate before proceeding.
- On pass: update the Phase Gates table in PROGRESS.md — set "OpenSpec change validates (--strict)" to `PASS`.

### Phase 2: UX Design + Architecture (PARALLEL)

**Skip Phase 2 entirely if SIZE=small** — proceed directly to Phase 3. Scrum-master reads the OpenSpec change directly (and still writes tasks.md).

Otherwise, spawn ux-designer and architect simultaneously once the OpenSpec change is validated:

**Before spawning ux-designer:** Check if `docs/features/<feature-slug>/mockups/` exists (where `<feature-slug>` is the kebab-case feature name). If it exists, append the following mockup context to the ux-designer's prompt:
```
Framework-native mockup components were approved by the human during daytime preparation.
Location: docs/features/<feature-slug>/mockups/  (one .tsx/.vue file per screen)
Read index.tsx for the full screen overview, then read each USxx*.tsx.
Your UX-DESIGN.md MUST align with the approved mockup structure. Do not redesign
approved screens. Enrich with: keyboard navigation, accessibility, responsive behavior,
micro-interactions, and transition details not captured in mockups.
Reference mockup filenames inline: "As shown in US01MainView.tsx, ..."
```

**Before spawning architect:** Check if `docs/features/<feature-slug>/mockups/` exists. If it exists, append to the architect's prompt:
```
Approved mockup components exist at docs/features/<feature-slug>/mockups/.
Read them to understand the frontend component scope and structure required.
These are the approved screens — the frontend component list in your design.md
should align with the mockup component structure.
```

- **ux-designer** reads the OpenSpec change (proposal.md + delta specs) and produces **UX-DESIGN.md** at `<feature-docs>/<slug>/UX-DESIGN.md` (combining research from Phase 1 with the change) — spawned with `mode: "bypassPermissions"`
- **architect** reads the OpenSpec change, researches existing code patterns, designs the technical solution, produces **design.md** at `openspec/changes/<slug>/design.md`
  - Mode: `plan` when AUTO_MODE=false AND SIZE=large; `bypassPermissions` when AUTO_MODE=true OR SIZE=medium
  - If AUTO_MODE=true, append `AUTO_MODE=true` to the architect's prompt

Both agents work from the OpenSpec change in parallel. The architect does NOT need to wait
for UX Design.

**Mockup generation (after ux-designer + architect complete):**

Check if `docs/features/<feature-slug>/mockups/` already exists (created by daytime preparation):

- **If it DOES exist (daytime-prep mockups)**: Skip mockup-designer and mockup-validator.
  The existing mockups count as already approved. Proceed directly to validation below.

- **If it does NOT exist**: spawn the mockup pipeline sequentially:
  1. Spawn **mockup-designer** with `mode: "bypassPermissions"`. Pass the feature slug and
     a note: "Generate framework-native mockup components from the OpenSpec change (openspec/changes/<slug>/proposal.md + delta specs) and UX-DESIGN.md.
     Read existing UI components and patterns from the codebase before creating any file.
     Output directory: docs/features/<feature-slug>/mockups/ (all files go here).
     Mockup preview port: <MOCKUP_PORT from config, default 3100>.
     Mockup Component Schema: <MOCKUP_SCHEMA_PATH from config — if non-empty, read this file first and use it as the authoritative component reference>."
     Wait for completion.
  2. Spawn **mockup-validator** with `mode: "bypassPermissions"`. Pass the feature slug.
     Wait for completion.
  3. If mockup-validator reports FAILED:
     - Re-spawn mockup-designer with the note: "MOCKUP-VALIDATION.md reported failures.
       Fix the identified issues and regenerate the mockup components." Wait for completion.
     - Re-spawn mockup-validator. Wait for completion.
     - If still FAILED after retry: log the failures and proceed (do not block the workflow).

**VALIDATE Phase 2 artifacts** before proceeding to the user checkpoint:
- Read `openspec/changes/<slug>/design.md` — must exist and contain at minimum
  one of: backend endpoints section OR frontend components section, AND a File Inventory section.
- Read `<feature-docs>/<feature-name>/UX-DESIGN.md` — must exist and contain at least one
  user flow.
- If design.md is missing or incomplete: re-spawn `architect` (same mode as before)
  with the note: "openspec/changes/<slug>/design.md is missing or incomplete. Please regenerate it covering:
  backend endpoints, database entities, frontend components, and File Inventory."
  Wait for completion, re-validate.
- If UX-DESIGN.md is missing: re-spawn `ux-designer` with `bypassPermissions` with the note:
  "UX-DESIGN.md is missing. Please produce it from the OpenSpec change (proposal.md + delta specs) and your Phase 1 research."
  Wait for completion.

**Start mockup preview server** (before user checkpoint, skip if AUTO_MODE=true):
- Run in background: `cd docs/features/<feature-slug>/mockups && npm run dev`
  (uses project root `node_modules` automatically — no install needed)
- The server starts on the configured Mockup Preview Port (default 3100).
- Print: "Mockup preview running at http://localhost:<MOCKUP_PORT>"

**USER CHECKPOINT** (conditional):
- **AUTO_MODE=true**: Log "AUTO_MODE: Architecture, UX Design and Mockups auto-approved."
  and proceed immediately to Phase 3.
- **AUTO_MODE=false**: Present the full artifact set to the user and ask:
  "UX flows, architecture, and mockups are ready. Mockup preview is running at
  http://localhost:<MOCKUP_PORT> — open it to review screens interactively.
  Any changes before we proceed to development?"
  Show the user:
  - `<feature-docs>/<feature-name>/UX-DESIGN.md`
  - `openspec/changes/<slug>/design.md`
  - `<feature-docs>/<feature-name>/MOCKUP-VALIDATION.md` (or note that daytime-prep mockups
    were used if applicable)
  Wait for user approval before continuing.

### Phase 3: Task Breakdown
Spawn scrum-master with `mode: "bypassPermissions"`:
- **scrum-master** reads `openspec/changes/<slug>/design.md` and the delta specs, writes the
  canonical checklist to `openspec/changes/<slug>/tasks.md` (grouped by requirement/user story,
  `- [ ] N.N` items — `openspec archive` later refuses to run until every box is checked),
  then creates all TaskCreate tasks from it with these rules:
  - **Migration ownership**: Only `backend-dev-1` creates database migrations. `backend-dev-2` tasks that need migrations are blocked by `backend-dev-1`'s migration tasks
  - **No file conflicts**: No two developers edit the same file
  - **Task dependencies**: Set `blockedBy` relationships where needed
  - Assigns every developer task to a lane (`frontend-dev-1`, `backend-dev-1`, ... per SIZE) as its owner
  - **Self-contained task descriptions**: each task is done by a fresh agent that sees only the
    task, so its description lists the files to create/change, the `design.md` section(s) to
    follow (by heading), and the acceptance criteria. Keep each task to roughly one commit.

**VALIDATE Phase 3 task breakdown** before proceeding to Phase 4:
- Call TaskList and count tasks assigned to developers (frontend-dev-*, backend-dev-*).
- Must have at least 2 developer tasks AND all developer tasks must have a user story prefix (`[US01]`, `[US02]`, etc.) in their subject.
- Read `openspec/changes/<slug>/tasks.md` — must exist and mirror the created tasks.
- If fewer than 2 developer tasks exist OR tasks are missing user story prefixes OR tasks.md is missing: re-spawn `scrum-master` with `bypassPermissions` and append: "Task breakdown is incomplete. Re-read openspec/changes/<slug>/design.md, write tasks.md, and create ALL developer tasks. Every task subject must start with a user story prefix like [US01]. Ensure file conflict and migration ownership rules are applied." Wait for completion, re-validate.

### Phase 4: Build + Test (ALL PARALLEL, one agent per task)
Follow the **Dispatch Model** above. Every agent uses `mode: "bypassPermissions"` and `run_in_background: true`. At the start of Phase 4:
- **Developers**: for each lane in the SIZE configuration (frontend-dev-1 always; frontend-dev-2 and backend-dev-1 medium/large; backend-dev-2 large), start a fresh `frontend-dev` / `backend-dev` agent on the lane's first unblocked task. Each agent implements that one task, makes one atomic commit, ticks the matching checkbox in `openspec/changes/<slug>/tasks.md`, marks the task completed, reports, and exits. When it reports, start a `code-reviewer` for that task and the next unblocked task in the same lane.
- **qa-engineer**: writes test case `.md` files organized by user story (one agent, runs to completion)
- **tech-lead** (long-lived, the only one): runs the compile gate (compile backend + frontend + lint), starts the app, and reports "app ready". Afterwards it acts only on SendMessage from the lead.
- **code-reviewer**: one per completed task. Approve → the task is review-complete. Changes requested → start a fresh developer in the same lane with the findings and the commit sha.
- **manual-tester**: one per user story, started once ALL the story's tasks are approved, its test cases exist, and the app is ready (ask tech-lead to rebuild/restart first if code changed since the last start). Does not wait for other stories.
- **qa-automation** (medium/large only): one per user story, started after the story passes manual testing.

**Progress report** — print when a story changes state or a bug is filed (not after every message):

Call TaskList and output a compact status block in this exact format:
```
─────────────────────────────────────────
  BACKEND  ██████████  6/6  done ✅
  FRONTEND ░░░░░░░░░░  0/5  pending  (T16 in progress by frontend-dev-1)
  QA       ██████████  test cases ready ✅
  COMPILE  🔨 tech-lead running now
  TESTING  ⏳ waiting for compile gate
─────────────────────────────────────────
```
Rules for the report:
- **BACKEND / FRONTEND**: count tasks assigned to backend-dev-* / frontend-dev-*. Fill bar: `█` for each completed, `░` for each pending (scale to 10 chars). Show `done ✅` when all complete, otherwise show the in-progress task ID and owner.
- **QA**: `test cases ready ✅` when qa-engineer is done, otherwise `⏳ writing test cases`.
- **COMPILE**: `✅ app ready` after tech-lead signals compile gate passed; `🔨 running now` while active; `⏳ waiting` before started.
- **TESTING**: `✅ all stories pass` when manual-tester is done; show current story being tested otherwise.
- Omit rows that don't apply to the current SIZE (e.g., no BACKEND row for small).
- Print it on story state changes and new bugs only — each print costs a TaskList call in the lead's (large) context.

### Phase 4 Flow:
```
Fresh dev agent per task -> one atomic commit -> exits
       |
       v
Fresh code-reviewer per task (changes requested -> fresh dev agent, same lane)
       |
       v  (per story — no waiting for other stories)
ALL tasks for US01 reviewed + US01 test cases ready
       |
       v
Fresh manual-tester tests US01 immediately
       |
       +-- pass -> fresh qa-automation writes E2E for US01
       +-- fail -> bug task -> fresh dev fixes -> fresh reviewer -> fresh tester retests failed cases
            (if same test case fails 2+ times -> escalate to tech-lead)

Meanwhile: US02 development continues in parallel -> reviewed -> manual-tester tests US02 -> ...
```

### Phase 5: Integration Verification
After all tasks are complete, reviewed, and tested:
Each item below is a fresh one-shot agent (except tech-lead, messaged as before); run them in parallel:
- **tech-lead**: full app restart, regression check
- **qa-automation**: runs the full E2E test suite
- **manual-tester** (`FINAL SMOKE MODE`): final smoke test of the complete feature flow end-to-end
- **code-reviewer** (`FEATURE REVIEW MODE`): reviews the full feature diff (all changes from feature branch)
- **quality-metrics-collector**: Spawn `quality-metrics-collector` with `mode: "bypassPermissions"` to collect quantitative quality metrics and produce QUALITY-METRICS.md
- **security-auditor** (conditional): If the feature diff touches any of these file patterns, spawn `security-auditor` with `mode: "bypassPermissions"` for a focused security review:
  - Auth files: `**/auth/**`, `**/login*`, `**/session*`, `**/token*`, `**/jwt*`, `**/oauth*`
  - Security config: `**/security*`, `**/cors*`, `**/csrf*`, `**/permissions*`, `**/roles*`
  - Database migrations: `**/migration*`, `**/migrate*`
  - Route definitions: `**/route*`, `**/router*`, `**/middleware*`
  - Environment/secrets: `**/.env*`, `**/secret*`, `**/credential*`

  To detect: run `git diff --name-only origin/main...HEAD` and match against the patterns above.
  If any match, spawn security-auditor with the prompt: "Review the feature branch diff for security issues. Focus on: auth changes, route/middleware changes, migration safety, exposed secrets, and input validation. Feature: <feature-name>. Run `git diff origin/main...HEAD` to see all changes."

  **Security gate**: If security-auditor reports any **Critical** findings, do NOT proceed to Phase 6. Report the findings to the team lead and create fix tasks for the appropriate developers. Re-run security-auditor after fixes are applied.

**Phase 5 gate enforcement**: Before proceeding to Phase 6, read the Phase Gates table from PROGRESS.md. Verify that ALL gates required by Phase 6 show PASS. If any gate shows FAIL or BLOCKED:
- Log: `⛔ Phase 6 blocked — gate "<gate name>" is <status>: <blocker description>`
- Do NOT proceed until the blocker is resolved
- Update the gate status in PROGRESS.md as agents complete their checks

### Phase 6: Ship
- Verify every checkbox in `openspec/changes/<slug>/tasks.md` is ticked (`- [x]`); tick any
  that correspond to completed+reviewed tasks the devs missed.
- **tech-lead**: creates a PR from the feature branch to main
- Do NOT run `openspec archive` here — archiving happens post-merge on main (the /ship
  command owns it). Archiving on the feature branch would fold the deltas into the living
  specs before the code lands.
- Team lead reports completion to the user with a summary

## Parallel Execution Rules

- From Phase 4 onward, work runs in parallel across lanes and stories, with one short-lived agent per task / review / story (see Dispatch Model); only tech-lead is long-lived
- **Story-level testing**: manual-tester begins testing each user story as soon as ALL dev tasks for that story are code-reviewed AND qa-engineer's test cases for that story are ready. Does NOT wait for other stories — testing and development run in parallel across stories.
- **Story-level E2E**: qa-automation writes E2E tests per user story — after manual-tester passes all scenarios for a story, qa-automation writes the E2E tests for that story
- When manual-tester or tech-lead files a bug, the lead starts a fresh developer in the matching lane as soon as that lane is free
- After the fix, a fresh code-reviewer reviews it, then a fresh manual-tester retests only the failed cases of that story
- **Bug fix cycle detection**: if manual-tester retests the same test case 2+ times and it still fails, escalate to tech-lead for root cause analysis instead of creating another fix task
- This review-test-fix-retest loop continues until all test cases pass

## Compile Gate

Before manual-tester begins testing, tech-lead MUST confirm:
1. Backend compiles without errors
2. Frontend compiles without errors
3. No lint errors
4. App starts and is accessible
Only then does tech-lead signal "app ready" to the lead, who starts story testing.

## Git Strategy

- **Feature branch**: `feature/<feature-name>` created at boot (before Phase 1)
- **Atomic commits**: Each completed task = one commit with descriptive message
- **Commit format**: `<scope>: <description>` (e.g., `backend: add User entity and migration`)
- **PR**: Created at Phase 6 by tech-lead after all verification passes

## Progress Tracking

The team maintains a shared **PROGRESS.md** file at `<feature-docs>/<feature-name>/PROGRESS.md` that provides a single-file view of overall workflow status. All agents update this file at key milestones.

- **Created by**: Team lead at the start of Phase 1
- **Updated by**: Every agent at their key milestones (artifact completion, task creation, reviews, testing, etc.)
- **Purpose**: Human-readable progress dashboard — useful for both the team lead and the human user

The team lead creates the initial PROGRESS.md using this template:

```markdown
---
feature: <feature-name>
type: progress
---

# Progress: <feature-name>

## Current Phase
Phase 1 — Requirements + UX Research

## Phase Status

| Phase | Status | Agent(s) |
|-------|--------|----------|
| Phase 1: Requirements + UX Research | In Progress | product-owner, ux-designer |
| Phase 2: UX Design + Architecture | Pending | ux-designer, architect |
| Phase 3: Task Breakdown | Pending | scrum-master |
| Phase 4: Build + Test | Pending | all |
| Phase 5: Integration Verification | Pending | — |
| Phase 6: Ship | Pending | — |

## Phase Gates

| Gate | Required By | Status | Blocker |
|------|------------|--------|---------|
| OpenSpec change validates (--strict) | Phase 2 | Pending | — |
| UX-DESIGN.md exists | Phase 3 | Pending | — |
| design.md exists + File Inventory | Phase 3 | Pending | — |
| tasks.md written by scrum-master | Phase 4 | Pending | — |
| ≥2 developer tasks with US prefix | Phase 4 | Pending | — |
| Compile gate passes (backend + frontend) | Phase 5 | Pending | — |
| All manual tests pass | Phase 5 | Pending | — |
| Security review clear (if triggered) | Phase 6 | Pending | — |
| AC traceability 100% | Phase 6 | Pending | — |
| Definition of Done — all 10 checks pass | Phase 6 | Pending | — |
| Quality metrics ≠ FAIL | Phase 6 | Pending | — |

## Artifacts

| Document | Status | Author |
|----------|--------|--------|
| openspec/changes/<slug>/ (proposal + deltas) | Pending | product-owner |
| UX-DESIGN.md | Pending | ux-designer |
| openspec/changes/<slug>/design.md | Pending | architect |
| openspec/changes/<slug>/tasks.md | Pending | scrum-master |

| docs/features/<feature-slug>/mockups/ | Pending | mockup-designer |
| MOCKUP-VALIDATION.md | Pending | mockup-validator |

## Development Tasks
<!-- scrum-master populates this after Phase 4 -->

## Code Reviews
<!-- code-reviewer updates this -->

## Test Cases
<!-- qa-engineer updates this -->

## Testing
<!-- manual-tester updates this -->

## E2E Automation
<!-- qa-automation updates this -->

## Bugs
<!-- manual-tester / tech-lead add bugs here -->

## Timeline
<!-- all agents append entries -->

## Regression Baseline
<!-- tech-lead fills this before creating feature branch -->

## Definition of Done
<!-- tech-lead fills this before PR creation -->

## Quality Metrics
<!-- quality-metrics-collector fills this during Phase 5 -->

## Session Cost

| Item | Value |
|------|-------|
| Total Cost (USD) | $0.00 — update from statusline before merging |
| Feature Branch | feature/<feature-name> |
| PR URL | — |
| Completed | <!-- tech-lead: fill with completion date --> |

## Related Docs
- OpenSpec change: `openspec/changes/<slug>/` (proposal, design, tasks, delta specs)
- [[UX-DESIGN|UX Design]]
```

> **Note on mockup rows**: When creating PROGRESS.md, if `docs/features/<feature-slug>/mockups/` already
> exists (daytime prep was done), pre-fill both mockup rows as `Done` instead of `Pending`.
> Otherwise leave them as `Pending` — the mockup agents will update them during Phase 2.

## Retest Mode

If `$ARGUMENTS` starts with `--retest`, enter retest mode instead of the full workflow:

1. **Parse arguments**: Extract the feature name (e.g., `--retest user-settings`)
2. **Skip Phases 1-3 entirely** — do NOT spawn product-owner, ux-designer, architect, scrum-master, frontend-dev-2, backend-dev-2, qa-engineer, or qa-automation
3. **Read existing context**:
   - Test cases from the **Test Cases** path in the project config relevant to the feature
   - Feature docs from the **Feature Docs** path in the project config for `<feature-name>/`
4. **Start the environment**: spawn **tech-lead** (`bypassPermissions`, long-lived) to start the full environment, run the compile gate and report "app ready".

5. **Then dispatch one-shot agents** (Dispatch Model, all `bypassPermissions`, `run_in_background: true`):

| Agent Type | Retest Role |
|-----------|-------------|
| `manual-tester` | One per user story (`ONE-STORY MODE`), testing every scenario of that story from the existing test cases |
| `frontend-dev` / `backend-dev` | One per bug (`ONE-TASK MODE`), lanes `frontend-dev-1` / `backend-dev-1` — no developer stands by idle |
| `code-reviewer` | One per fix (`ONE-TASK MODE`) |

### Retest Phases

- **Phase R1**: tech-lead starts the app and runs the compile gate
- **Phase R2**: one manual-tester per story tests all its scenarios and files bugs
- **Phase R3** (loop): per bug, fresh dev fixes -> fresh code-reviewer reviews -> fresh manual-tester retests that story's failed cases -> repeat until all pass (same test case failing 2+ times -> escalate to tech-lead)
- **Done**: when every story's manual-tester reports all test cases pass with no remaining bugs

The feature to implement/retest: $ARGUMENTS
