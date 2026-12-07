# Issue Intake (sp-intake) — Design

Date: 2026-12-06
Status: approved by Tulio (in-session); spec pending review
Branch: `feat/issue-intake` off `main` (fork: `tuliofaria/superpowers`)

## Problem

The factory (`sp-factory`, `sp-issue`) starts every issue with a
brainstorming pass and, under `gates: async`, a plan gate. In the first live
runs, most of that pass went to filling gaps the issue author could have
answered in a minute: goal, acceptance criteria, scope, constraints. The
answers then arrive as comments on a plan, one gate round later.

Tulio thinks out loud and prefers voice. He wants to describe a task by
voice, directly in the Claude app (phone or desktop), and end up with an
issue complete enough that the factory's plan is a formality, or can be
skipped.

## Goal

- A skill, `sp-intake`, that turns a spoken or typed brain dump into a
  well-specified GitHub issue, in one short conversation.
- The issue carries the author's decisions in a form `sp-issue` treats as
  answers, so the run does not re-ask them.
- When the agent running the issue thinks a decision is wrong, it stops and
  asks instead of silently following or silently overriding it.

## Non-goals

- No new runner, server or bot. The skill runs inside the Claude app (voice
  mode or chat) and inside Claude Code / T3.
- No implementation design during intake. Intake asks *what* and *why*,
  never *how*.
- No change to how the foreman picks work. The queue stays `ai-ready`.
- ChatGPT support. Its voice mode does not call MCP tools.

## Decisions taken in brainstorming

| Topic | Decision |
|---|---|
| Queue | With no open questions, the issue goes straight to `ai-ready`. With open questions, it is created without `ai-ready`. |
| Disagreement | If the agent disagrees with a decision in the issue, it stops and asks (gate or `needs-human`), with its reasons and an alternative. |
| Repo | Use the repo Tulio names. Otherwise infer it and confirm before creating. |
| Context | Light: the repo README, `CLAUDE.md` / `AGENTS.md`, and a search for open duplicates. No deep code reading. |
| Gate skip | The skill suggests `plan-gate:skip` when it qualifies, and adds it only after Tulio says yes. |
| Channel | GitHub's official remote MCP server, added as a claude.ai custom connector, authenticated with a fine-grained PAT. |
| Location | `skills/sp-intake/` in this fork, next to `sp-issue`, because the issue format is a contract between the two. |

## Part 1 — The conversation

Conversation language: the language Tulio speaks (Portuguese). Issue
language: English, matching the rest of the factory's artifacts.

Steps:

1. **Dump.** Tulio talks freely. The skill listens and does not interrupt
   with questions until he stops.
2. **Repo.** If he named one, use it. Otherwise infer it: list the policy
   owner's repos (`backlog.owner` in `factory.json`), rank them by fit with
   the dump, and confirm the best match by name ("motobay, right?"). Then
   read that repo's `.superpowers.json` on the default branch:
   - `"factory": true` → continue;
   - otherwise → say the repo is not opted in; the issue is created without
     `ai-ready`.
3. **Light context.** Read the README and `CLAUDE.md` / `AGENTS.md` of the
   repo, enough to use the project's own words. Search open issues for
   duplicates; if one looks like the same thing, ask "same thing, or new?"
   and on "same", offer to add the dump as a comment there instead.
4. **Gaps.** Ask about what is missing, one question at a time, at most
   about six in total, in this order of priority:
   - goal (why this matters);
   - the user-visible change (expected behavior);
   - acceptance criteria (how we know it is done);
   - out of scope;
   - constraints: migration, production data, secrets, deadline.

   No implementation questions. A question Tulio cannot or will not answer
   becomes an open question in the issue. Decisions he states along the way
   are recorded with their reason.
5. **Gate skip offer.** Offer `plan-gate:skip` only when all hold:
   - the task is small and every point is decided (no open questions);
   - nothing in it hits a gate-skip trigger
     ([protocol.md](../../../skills/sp-factory/protocol.md#gate-skip)):
     migration, auth/permissions, payments/billing, infra/deploy, CI,
     secrets, data deletion;
   - the resolved `allowGateSkip` is `true` (`.superpowers.json` first, then
     the repo's profile in `factory.json`).

   The label is added only on an explicit yes. The worker still re-checks
   every trigger at run time.
6. **Read back and create.** Read back title, repo and labels in one or two
   sentences, create the issue, and say its number. Labels:
   - `ai-ready` only when there are no open questions and the repo is opted
     in;
   - `plan-gate:skip` only on Tulio's yes.

### Issue format

The body's first line is the marker, then fixed sections:

```markdown
<!-- sp-intake v1 -->
## Context
## Goal
## Expected behavior
## Acceptance criteria
## Out of scope
## Decisions
## Open questions
```

- `## Decisions`: one bullet per decision, each with its reason
  ("Use X — because Y").
- `## Open questions`: only when there are any.
- Empty sections other than these two are omitted, never filled with
  placeholders.
- `v1` is the format version. A format change bumps it.

## Part 2 — Channel, adapters and setup

`skills/sp-intake/SKILL.md` says *what* to do (list repos, read files,
search issues, create an issue with labels). Two adapter sections say *how*:

| Operation | Claude app (GitHub MCP) | Claude Code / T3 (`gh`) |
|---|---|---|
| List repos | repo search tool | `gh repo list <owner>` |
| Read a file | file contents tool | `gh api repos/<o>/<r>/contents/<path>` |
| Search issues | issue search tool | `gh search issues --repo <o>/<r>` |
| Create issue + labels | issue create tool | `gh issue create --label` |

MCP tool names appear only as hints; the server may rename them.

**Policy repo.** The skill names no owner and no policy repo in its text. It
takes the policy repo (`<owner>/<repo>`, e.g. the factory home) from, in
order: the skill argument; the user's own instructions (claude.ai profile
preferences, or `CLAUDE.md` in Claude Code); asking once.

**App setup**, documented in the README:

1. A fine-grained PAT, resource owner the org: Issues read/write, Contents
   read-only, Metadata read-only. No pull requests, no admin.
2. A custom connector in Settings → Connectors, URL
   `https://api.githubcopilot.com/mcp/`, header
   `Authorization: Bearer <token>`. Limit the toolsets to issues and repos
   if the server allows it.
3. Upload the skill in Settings → Capabilities → Skills. The README gives
   the `zip` command for the folder.

**Drift.** The app holds a copy of the skill. The `v1` marker lets
`sp-issue` notice a format it does not know (Part 3). Re-upload the zip when
the format changes.

## Part 3 — How sp-issue reads an intake issue

Applies only to issues whose body starts with `<!-- sp-intake v1 -->`. Other
issues are unchanged.

1. **Decisions bind.** Each `## Decisions` item counts as an answer from the
   human partner given before the run, with the same weight as answers in
   comments after `needs-human`. Brainstorming does not re-ask a decided
   point and does not replace it with an assumption. Gaps the decisions do
   not cover follow today's rules (a written assumption, or `needs-human`
   when product-changing). An `## Open questions` item still unanswered (not
   edited into the body, not answered in a comment) is such a gap.
2. **Objection.** The agent objects to a decision when the decision:
   - contradicts the code (e.g. a field that does not exist);
   - is unsafe;
   - contradicts another decision;
   - misses a materially simpler path to the same `## Goal`.

   Style preferences are not objections. An objection is a **gate trigger**,
   like the gate-skip triggers, and overrides `plan-gate:skip`. It applies to
   plans and decompositions alike; children created from a decomposition
   carry the parent's decisions that concern them.
   - `gates: async`: the plan follows the issue's decision. Under
     **Needs attention** it states "The issue decides X; I think it is
     wrong because Y; I propose Z." Approval keeps X; feedback asking for Z
     is a normal revision.
   - `gates: auto`: there is no plan gate, so the run stops at
     `needs-human` with the same objection. The agent neither proceeds with
     a decision it objects to nor swaps it on its own.
3. **Format version.** `sp-issue` knows `v1`. Any other version: treat the
   issue as an ordinary issue and say so under **Needs attention**.

Files:

- `skills/sp-factory/protocol.md`: new `## Intake issues` (marker, sections,
  binding decisions, objection); the objection added to the `## Gate skip`
  trigger list.
- `skills/sp-issue/SKILL.md`: the new/continue stage points to
  `protocol.md#intake-issues`.
- `skills/sp-issue/unattended.md`: a row in the Approvals table (decisions
  bind) and a row in "When to stop for a human" (objection under `async` /
  `auto`).
- README, structural tests, version `6.4.2-tf.6`.

## Part 4 — Testing

1. **Viability on the phone (first plan task, a go/no-go gate).** Tulio
   sets up the PAT and connector, opens voice mode and asks it to list open
   issues of a repo and to create a test issue with a label. Target: a
   private sandbox repo in the org, without `"factory": true`, created only
   with Tulio's yes. If voice mode cannot call the tools, the plan stops and
   the channel is reassessed (e.g. dictation in a normal chat).
2. **Structural tests** in `tests/project-config/test-skill-structure.sh`:
   `sp-intake` exists with frontmatter and both adapters; the marker and all
   sections are present; no hard-coded owner; `protocol.md` has
   `## Intake issues` and the new trigger; `sp-issue` links
   `protocol.md#intake-issues`; the new `unattended.md` rows exist; versions
   agree across manifests.
3. **Behavior checks**, run in Claude Code (text, `gh` adapter) against the
   sandbox:
   - `sp-intake` on a simulated dump: at most ~6 questions, one at a time;
     Portuguese conversation, English issue; `ai-ready` only without open
     questions; gate skip offered, never applied without a yes.
   - `sp-issue` on an intake issue with good decisions: the plan does not
     re-ask them and follows them.
   - `sp-issue` on an intake issue with a planted bad decision: under
     `async`, the X/Y/Z objection under **Needs attention**; under `auto`,
     `needs-human`. Run once **before** the `sp-issue` change as a baseline.
4. **End to end.** Tulio dictates a small real task for a factory repo by
   voice; the issue lands `ai-ready`; the foreman dispatches it; `sp-issue`
   honors the decisions; the run ends at the PR. Results recorded.

## Risks

- **Voice mode may not call connector tools** on every platform. Caught by
  test 1 before any skill text is written.
- **The PAT lives in claude.ai.** Scope is limited to issues and read-only
  contents; rotation is manual.
- **Skill copy drift in the app.** Mitigated by the format version.
- **Decisions can be wrong.** The objection rule makes the agent stop rather
  than build on them.
