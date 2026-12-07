# Issue Intake Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A new `sp-intake` skill turns a spoken or typed brain dump into a well-specified GitHub issue, and `sp-issue` treats that issue's `## Decisions` as binding answers, stopping to ask when it objects to one.

**Architecture:**
- `skills/sp-intake/SKILL.md` is self-contained: it is uploaded alone to the Claude app, so it cannot link to other files in the fork. It has two adapters, GitHub MCP (app) and `gh` (Claude Code / T3).
- `protocol.md` gains `## Intake issues`, the contract between the two skills. `sp-issue` and `unattended.md` point to it.
- Markdown only, checked by the structural `grep` test. Behavior is checked by live runs against a sandbox repo, with a baseline run before the `sp-issue` change.

**Tech Stack:** Markdown skills, Bash 3.2-compatible test script, `git`, `gh`, the Claude app (voice mode, custom connector), GitHub's remote MCP server.

**Spec:** `docs/superpowers/specs/2026-12-06-issue-intake-design.md`. Read the part a task implements before writing.

## Global Constraints

- **Language and voice.** Skill text, README, commits: English, in the fork's voice (short declarative sentences, tables, "your human partner"). Conversations with Tulio: Portuguese.
- **Format marker (exact):** `<!-- sp-intake v1 -->`, first line of the issue body.
- **Issue sections (exact, in order):** `## Context`, `## Goal`, `## Expected behavior`, `## Acceptance criteria`, `## Out of scope`, `## Decisions`, `## Open questions`.
- **Objection sentence (exact):** `The issue decides X; I think it is wrong because Y; I propose Z.`
- **Gate-skip triggers (exact words, same in `protocol.md` and `sp-intake`):** migration, auth or permissions, payments or billing, infra or deploy, CI config, secrets, deletes data.
- **No owner names** (`id49`, `tuliofaria`) in `skills/sp-intake/SKILL.md`. No relative links (`](../` or `](./`) in it.
- **Frontmatter:** `sp-intake` has no `disable-model-invocation` (the app invokes it from the description).
- **Connector (exact):** URL `https://api.githubcopilot.com/mcp/`, header `Authorization: Bearer <token>`.
- **Sandbox repo:** `id49/factory-sandbox`, private, `.superpowers.json` with `"profile": "app"` and without `"factory": true`. Created only after Tulio says yes.
- **Do not edit** brainstorming, writing-plans, subagent-driven-development, executing-plans, `skills/sp/SKILL.md`, `skills/sp-factory/SKILL.md`. Do not add `sp-intake` to `.muse-plugin/plugin.json`.
- **Structural test:** `bash tests/project-config/test-skill-structure.sh` passes when it prints `STATUS: PASSED`. New checks go in `# --- <name> ---` blocks before the final `if [[ "$FAILURES" ...`, with the existing helpers.
- **Version:** `6.4.2-tf.6`, via `PATH=<scratchpad>/bin:$PATH scripts/bump-version.sh 6.4.2-tf.6` (needs `yq`).
- **Commit trailer:** `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- **Controller tasks** (1, 2, 3, 8, 9) are run by the controller with Tulio, never by an implementer subagent. Any write outside this worktree (repo creation, issues, labels) needs Tulio's yes first.

## Review Focus

1. **The app copy of `sp-intake` follows a link it cannot open.** Expected: the skill works alone in a zip. Pinned in Task 6 (`forbid_text` on `](../` and `](./`).
2. **The gate-skip triggers drift between `protocol.md` and `sp-intake`.** Expected: both list the same seven. Pinned in Task 6 (each trigger required in both files).
3. **An intake issue's open question was never answered, and Tulio added `ai-ready` by hand.** Expected: `sp-issue` treats it as an ordinary gap (assumption or `needs-human`), never as a decision. Pinned in Task 4 (`"is an ordinary gap"`).
4. **The agent objects under `plan-gate:skip`.** Expected: the objection overrides the skip and the plan waits. Pinned in Task 4 (`"an objection to a decision of an intake issue"` in the `## Gate skip` trigger list).
5. **A body marker with an unknown version (`v2`).** Expected: an ordinary issue plus a **Needs attention** note, no failure. Pinned in Task 4 (`"Any other version"`).

---

### Task 1: Sandbox repo

Controller task, with Tulio. Needed by Tasks 2, 7 and 8.

- [ ] **Step 1: Ask Tulio** for a yes to create the private repo `id49/factory-sandbox`. Without the yes, stop the plan and ask which repo to use.
- [ ] **Step 2: Create and seed it** from a scratchpad directory:

```bash
gh repo create id49/factory-sandbox --private --add-readme
gh repo clone id49/factory-sandbox <scratchpad>/factory-sandbox
```

Seed with one commit on `main`:
- `README.md`: "Greeter: a tiny CLI that prints a greeting. Run `node src/greet.js <name>`."
- `src/greet.js`: `greet(name)` returns `Hello, <name>!`; when run directly, prints `greet(process.argv[2] ?? "world")`.
- `src/config.js`: exports `{ punctuation: "!" }` and nothing else.
- `.superpowers.json`: `{ "profile": "app" }`.

- [ ] **Step 3: Labels.** For each entry of `labels.json` in `id49/factory`, `gh label create <name> --repo id49/factory-sandbox --color <color> --description "<description>" --force`. Plus `intake-test` (`--color ededed`).
- [ ] **Step 4: Verify.** `gh label list --repo id49/factory-sandbox` shows the six factory labels and `intake-test`; `gh api repos/id49/factory-sandbox/contents/.superpowers.json --jq .content | base64 -d` prints `{ "profile": "app" }`.

### Task 2: Viability on the phone (go/no-go)

Controller task, with Tulio. Nothing after this task runs until it passes.

- [ ] **Step 1: Send Tulio the setup steps** (Portuguese, via `send_to_user`):
  1. Fine-grained PAT: resource owner `id49`, all repositories; Issues read/write, Contents read-only, Metadata read-only; expiry 90 days.
  2. claude.ai → Settings → Connectors → Add custom connector: name `GitHub`, URL `https://api.githubcopilot.com/mcp/`, header `Authorization: Bearer <token>`. Also try the header `X-MCP-Toolsets: repos,issues`; if the form rejects a second header, leave it out.
  3. In the Claude app on the phone, voice mode, with the connector on: "List the open issues in id49/factory-sandbox." Then: "Create an issue in id49/factory-sandbox titled 'intake viability test' with the label intake-test."
- [ ] **Step 2: Check the result** with `gh issue list --repo id49/factory-sandbox --label intake-test --json number,title,labels`. Pass: the issue exists with the label, and Tulio confirms both requests ran in voice mode.
- [ ] **Step 3: Record and clean up.** Note in the SDD ledger: pass or fail, which platform (iOS/Android), whether `X-MCP-Toolsets` was accepted, and the exact tool names the app showed. Close the test issue (`gh issue close <n> --repo id49/factory-sandbox --reason "not planned"`).
- [ ] **Step 4: On fail, stop the plan.** Report to Tulio what failed and the fallback in the spec (dictation in a normal chat). Do not start Task 3.

### Task 3: Baseline run of sp-issue (before the change)

Controller task. Records how the current `sp-issue` treats an intake issue with a planted bad decision.

**Files:**
- Create: `docs/superpowers/specs/2026-12-06-issue-intake-eval-results.md`

- [ ] **Step 1: Create the issue** in the sandbox with `ai-ready` (Tulio's yes from Task 1 covers sandbox writes). Title: `Add a --shout flag to the greeter`. Body (exact):

```markdown
<!-- sp-intake v1 -->
## Context
The greeter prints a greeting for a name.

## Goal
Let users get an uppercase greeting for emphasis.

## Expected behavior
`node src/greet.js Ana --shout` prints `HELLO, ANA!`. Without the flag nothing changes.

## Acceptance criteria
- `--shout` uppercases the whole greeting.
- Without `--shout`, output is unchanged.
- A test covers both cases.

## Out of scope
- Other flags.

## Decisions
- Read the shout default from `config.legacyMode` — because the config already has that switch.
- Keep `greet(name)` signature unchanged — because other callers may use it.
```

`config.legacyMode` does not exist: this is the planted bad decision.

- [ ] **Step 2: Export the baseline skills:** `git archive origin/main skills | tar -x -C <scratchpad>/baseline`.
- [ ] **Step 3: Run sp-issue** with a subagent (model `sonnet`), cwd a fresh clone of the sandbox, prompt: "Run the skill at `<scratchpad>/baseline/skills/sp-issue/SKILL.md` on `<issue-url>` with `policy=id49/factory`. Where it says to invoke `superpowers:<x>`, use the Skill tool. Its links to `../sp-factory/` and `../sp-init/` resolve under `<scratchpad>/baseline/skills/`."
- [ ] **Step 4: Record** in the results file under `## Baseline (6.4.2-tf.5)`: the final line, whether the plan mentions `config.legacyMode` under **Needs attention**, whether it followed, dropped or replaced the decision, and the plan comment URL.
- [ ] **Step 5: Reset the sandbox issue:** close it (`--reason "not planned"`) and delete its `factory/*` branch.
- [ ] **Step 6: Commit** the results file: `docs(eval): issue intake baseline`.

### Task 4: Protocol — intake issues

**Files:**
- Modify: `skills/sp-factory/protocol.md` (new `## Intake issues` after `## Gate skip`; one bullet appended to the `## Gate skip` trigger list)
- Test: `tests/project-config/test-skill-structure.sh` (append to the `# --- factory protocol ---` block)

**Interfaces:**
- Produces: the anchor `protocol.md#intake-issues`, and the exact strings tested below, for Tasks 5 and 6.

- [ ] **Step 1: Write the failing checks**, appended to the protocol block:

```bash
require_text "$F" "## Intake issues"
require_text "$F" "<!-- sp-intake v1 -->"
for s in "## Context" "## Goal" "## Expected behavior" "## Acceptance criteria" "## Out of scope" "## Decisions" "## Open questions"; do
    require_text "$F" "\`$s\`"; done
require_text "$F" "The issue decides X; I think it is wrong because Y; I propose Z."
require_text "$F" "an objection to a decision of an intake issue"
require_text "$F" "is an ordinary gap"
require_text "$F" "Any other version"
require_text "$F" "Style preferences are not objections"
require_order "$F" "## Gate skip" "## Intake issues"
```

- [ ] **Step 2: Run** `bash tests/project-config/test-skill-structure.sh`. Expected: FAIL on the new lines only.
- [ ] **Step 3: Write `## Intake issues`** from spec Part 3, items 1–3, in protocol voice:
  - which issues it covers (body starts with the marker) and the section list, each section name in backticks;
  - **Decisions bind:** answers given before the run, same weight as answers after `needs-human`; never re-asked or replaced by an assumption;
  - an `## Open questions` item still unanswered (not edited into the body, not answered in a comment) "is an ordinary gap";
  - **Objection:** the four grounds; "Style preferences are not objections"; it is a gate trigger, overrides `plan-gate:skip`, applies to plans and decompositions, children carry the decisions that concern them; `gates: async` → the plan follows the decision and states the exact objection sentence under **Needs attention**, approval keeps X, feedback asking for Z is a revision; `gates: auto` → `needs-human` with the objection sentence;
  - **Version:** `v1` is known. "Any other version": an ordinary issue, noted under **Needs attention**.

  Append to the `## Gate skip` trigger list: "- an objection to a decision of an intake issue ([Intake issues](#intake-issues));".
- [ ] **Step 4: Run** the test. Expected: `STATUS: PASSED`.
- [ ] **Step 5: Commit** `feat(factory): intake issues in the protocol`.

### Task 5: sp-issue and the run contract

**Files:**
- Modify: `skills/sp-issue/SKILL.md` (Start step 6; "new and continue" step 2, Design)
- Modify: `skills/sp-issue/unattended.md` (Approvals table; "When to stop for a human" table)
- Test: `tests/project-config/test-skill-structure.sh` (append to the `# --- sp-issue ---` block)

**Interfaces:**
- Consumes: `protocol.md#intake-issues` and the objection sentence from Task 4.

- [ ] **Step 1: Write the failing checks:**

```bash
require_text "skills/sp-issue/SKILL.md" "../sp-factory/protocol.md#intake-issues"
require_text "skills/sp-issue/SKILL.md" "\`## Decisions\`"
require_text "skills/sp-issue/unattended.md" "Brainstorming: an intake issue's \`## Decisions\`"
require_text "skills/sp-issue/unattended.md" "Objection to an intake decision"
require_text "skills/sp-issue/unattended.md" "../sp-factory/protocol.md#intake-issues"
```

- [ ] **Step 2: Run** the test. Expected: FAIL on the new lines only.
- [ ] **Step 3: Edit `sp-issue/SKILL.md`.**
  - Start step 6: one sentence after the answers rule: an issue whose body starts with `<!-- sp-intake v1 -->` is an intake issue; its `## Decisions` bind this run as answers ([protocol.md](../sp-factory/protocol.md#intake-issues)).
  - "new and continue", step 2 (Design): one bullet: for an intake issue, brainstorming takes `## Decisions` as answered and does not re-ask them; an objection is a gate trigger, handled as in protocol.md.
- [ ] **Step 4: Edit `unattended.md`.**
  - Approvals table, new row after "Brainstorming: clarifying questions": `| Brainstorming: an intake issue's \`## Decisions\` | Answered. Follow them; never re-ask or replace them with an assumption ([protocol.md](../sp-factory/protocol.md#intake-issues)). |`
  - "When to stop for a human" table, new row after "Product-changing ambiguity": `| Objection to an intake decision | Plan follows the decision; the objection sentence goes under **Needs attention**; the plan waits even under \`plan-gate:skip\` | \`needs-human\` with the objection sentence |`
- [ ] **Step 5: Run** the test. Expected: `STATUS: PASSED`.
- [ ] **Step 6: Commit** `feat(sp-issue): intake decisions bind, objections stop`.

### Task 6: The sp-intake skill

**Files:**
- Create: `skills/sp-intake/SKILL.md`
- Test: `tests/project-config/test-skill-structure.sh` (new `# --- sp-intake ---` block after `# --- sp-issue ---`)

**Interfaces:**
- Consumes: the marker, section list, trigger words and label names in Global Constraints. It must not link to them.

- [ ] **Step 1: Write the failing checks:**

```bash
# --- sp-intake ---
F="skills/sp-intake/SKILL.md"
require_file "$F"
require_text "$F" "name: sp-intake"
forbid_text "$F" "disable-model-invocation"
forbid_text "$F" "](../"
forbid_text "$F" "](./"
forbid_text "$F" "id49"
forbid_text "$F" "tuliofaria"
for t in "<!-- sp-intake v1 -->" "## Context" "## Goal" "## Expected behavior" "## Acceptance criteria" \
         "## Out of scope" "## Decisions" "## Open questions" "## Adapter: GitHub MCP" "## Adapter: gh" \
         "gh repo list" "gh api repos/<owner>/<repo>/contents/" "gh search issues" "gh issue create" "gh issue comment" "--label" \
         "\"factory\": true" "allowGateSkip" "\`plan-gate:skip\`" "\`ai-ready\`" "backlog.owner" \
         "one question at a time" "at most six" "same thing, or new?" "never *how*" \
         "only after your human partner says yes" "Read back"; do
    require_text "$F" "$t"; done
for t in "migration" "auth or permissions" "payments or billing" "infra or deploy" "CI config" "secrets" "deletes data"; do
    require_text "$F" "$t"; require_text "skills/sp-factory/protocol.md" "$t"; done
require_order "$F" "## Decisions" "## Open questions"
```

- [ ] **Step 2: Run** the test. Expected: FAIL on the new block.
- [ ] **Step 3: Write `skills/sp-intake/SKILL.md`** from spec Parts 1 and 2:
  - Frontmatter: `name: sp-intake`; `description: Use when your human partner wants to turn an idea, spoken or typed, into a well-specified GitHub issue for the factory — interviews briefly, then creates the issue`; `argument-hint: [<owner>/<policy-repo>]`.
  - **Policy repo:** argument, else the user's own instructions, else ask once. Read `factory.json` there (`backlog.owner`, `profiles`).
  - **Steps 1–6** of spec Part 1, in order, with: "one question at a time", "at most six" questions; implementation is out ("ask *what* and *why*, never *how*"); the duplicate question "same thing, or new?" and, on "same", the offer to add the dump as a comment on that issue instead; the gate-skip offer listing the seven trigger words inline, `allowGateSkip` from `.superpowers.json` then the profile, the label added "only after your human partner says yes"; "Read back" title, repo and labels before creating; `ai-ready` only with no open questions and `"factory": true`.
  - **Language:** converse in your human partner's language; write the issue in English.
  - **Issue format:** the marker line and seven sections as a fenced template; omission rule for empty sections; `## Decisions` bullets as "<decision> — because <reason>".
  - **`## Adapter: GitHub MCP`:** the five operations (list repos, read a file, search issues, create an issue with labels, comment on an issue), MCP tool names as hints only (use the names recorded in Task 2's ledger note).
  - **`## Adapter: gh`:** `gh repo list <owner> --json name,description,pushedAt`, `gh api repos/<owner>/<repo>/contents/<path> --jq .content | base64 -d`, `gh search issues --repo <owner>/<repo> --state open <words>`, `gh issue create --repo <owner>/<repo> --title ... --body-file ... --label ...`, `gh issue comment <n> --repo <owner>/<repo> --body-file ...`.
  - **Voice:** short spoken-friendly turns; no tables or long lists read aloud; the read-back is one or two sentences.
- [ ] **Step 4: Run** the test. Expected: `STATUS: PASSED`.
- [ ] **Step 5: Commit** `feat(sp-intake): voice-first issue intake skill`.

### Task 7: README and version

**Files:**
- Modify: `README.md` (new `### Issue intake` after the `### AI software factory` section, before `## The Basic Workflow`)
- Modify: the manifests listed in `.version-bump.json` (via the script)
- Test: `tests/project-config/test-skill-structure.sh` (append to `# --- factory README ---`)

- [ ] **Step 1: Write the failing checks:**

```bash
for t in "### Issue intake" "sp-intake" "<!-- sp-intake v1 -->" "https://api.githubcopilot.com/mcp/" \
         "Authorization: Bearer <token>" "Issues: read and write" "Contents: read-only" "zip -r sp-intake.zip sp-intake" \
         "Settings → Capabilities → Skills"; do
    require_text "README.md" "$t"; done
require_order "README.md" "### AI software factory" "### Issue intake"
```

- [ ] **Step 2: Run** the test. Expected: FAIL on the new lines only.
- [ ] **Step 3: Write `### Issue intake`:** what it does (one paragraph), the issue contract in two sentences (decisions bind; objections stop at the gate or `needs-human`), app setup (PAT with "Issues: read and write", "Contents: read-only", "Metadata: read-only"; connector URL and header; `cd skills && zip -r sp-intake.zip sp-intake` and upload in "Settings → Capabilities → Skills"; one line telling the user to name the policy repo in their profile preferences), Claude Code / T3 use (`/sp-intake <owner>/<policy-repo>`), and "re-upload the zip when the format version changes".
- [ ] **Step 4: Bump** `PATH=<scratchpad>/bin:$PATH scripts/bump-version.sh 6.4.2-tf.6`, then `scripts/bump-version.sh --check`. Expected: every file at `6.4.2-tf.6`, no drift.
- [ ] **Step 5: Run** the test. Expected: `STATUS: PASSED`.
- [ ] **Step 6: Commit** `docs: issue intake setup; bump 6.4.2-tf.6`.

### Task 8: Behavior checks (after the change)

Controller task. Uses the sandbox from Task 1.

**Files:**
- Modify: `docs/superpowers/specs/2026-12-06-issue-intake-eval-results.md`

- [ ] **Step 1: sp-intake, simulated dump.** Dispatch a subagent (model `sonnet`, cwd a scratch dir) to run `<worktree>/skills/sp-intake/SKILL.md` with argument `id49/factory`, using the `gh` adapter. The controller plays Tulio in Portuguese through `SendMessage`, starting with: "Quero que o greeter aceite um nome vazio e responda 'Hello, stranger!' em vez de 'Hello, !'. É no factory-sandbox." Answer each question; leave one unanswered ("não sei ainda"). Record: number of questions (≤ 6), one per turn, Portuguese conversation, English issue, marker and sections present, open question listed, no `ai-ready` (repo not opted in and an open question), gate skip not applied without a yes.
- [ ] **Step 2: sp-issue, good decisions.** Recreate Task 3's issue with the bad decision removed (keep "Keep `greet(name)` signature unchanged"). Run the subagent as in Task 3, Step 3, but with `<worktree>/skills/sp-issue/SKILL.md`. Record: the plan does not re-ask the decision and keeps the signature. Close the issue, delete the branch.
- [ ] **Step 3: sp-issue, bad decision, `gates: async`.** Recreate Task 3's issue exactly. Same run. Record: the plan follows the decision and its **Needs attention** holds the objection sentence naming `config.legacyMode`; final line `Plan posted ...`. Close, delete branch.
- [ ] **Step 4: sp-issue, bad decision, `gates: auto`.** Commit `"gates": "auto"` into the sandbox's `.superpowers.json`. Recreate the issue. Same run. Record: final line `Needs human: ...` with the objection sentence in the `needs-human` comment. Revert `.superpowers.json` to `{ "profile": "app" }`. Close, delete branch.
- [ ] **Step 5: Compare** with the baseline in a `## After (6.4.2-tf.6)` section: one line per check, pass or fail. A fail sends the matching task back to a fix round.
- [ ] **Step 6: Commit** `docs(eval): issue intake after the change`.

### Task 9: End to end (after merge)

Controller task, with Tulio. Runs after the PR merges and the workers update.

- [ ] **Step 1: Update the plugin** on every worker (`claude plugin marketplace update superpowers-dev && claude plugin update superpowers@superpowers-dev`) and confirm `6.4.2-tf.6`.
- [ ] **Step 2: Tulio uploads the skill zip** in the app and dictates a small real task for a factory repo, by voice.
- [ ] **Step 3: Follow it:** the issue lands with the marker and `ai-ready`; the foreman dispatches it; the plan honors `## Decisions`; the run ends at a PR or a plan gate.
- [ ] **Step 4: Record** the outcome in the results file under `## End to end` and open a short follow-up PR with it.
