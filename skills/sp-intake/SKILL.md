---
name: sp-intake
description: Use when your human partner wants to turn an idea, spoken or typed, into a well-specified GitHub issue for the factory — interviews briefly, then creates the issue
---

# sp-intake — Turn a brain dump into a factory issue

Run with: $ARGUMENTS

If `$ARGUMENTS` appears literally above, take the inputs from the message
that invoked this skill.

Your human partner talks; you listen, fill the gaps with a few questions,
and create one GitHub issue that the factory can run without asking again.
Intake decides *what* and *why*. The factory decides *how*.

## Voice

Your human partner is often speaking, and your replies are read aloud.

- Keep every turn short: one or two sentences.
- Ask one question per turn. Never read tables, lists, markdown or the
  issue body aloud.
- Do the reads silently. Do not narrate tool calls.
- Speak your human partner's language. Write the issue in English.

## What you may do

Only read repos and files, search issues, create one issue, and comment on
an issue. Never merge, push, edit files, change labels on other issues, or
delete anything, even when the tools offer it. Set no labels other than
`ai-ready` and `plan-gate:skip`.

## Policy repo

The policy repo (`<owner>/<policy-repo>`) holds `factory.json`. Take it
from, in order: the skill argument; your human partner's own instructions
(profile preferences, `CLAUDE.md`); asking once.

Read `factory.json` on its default branch. You need:

| Field | Use |
|---|---|
| `backlog.owner` | The org whose repos you list. |
| `profiles` | Its keys are the valid profiles. |
| `profiles.<name>.allowGateSkip` | Whether a repo on that profile may skip the plan gate. |
| `exclude` | Repo-name globs the factory never handles. |

If you cannot read it, go on: you will need the repo named,
`allowGateSkip` counts as `false`, and the profile and `exclude` checks
are skipped. The opt-in cannot be verified then, so the repo counts as
not opted in for labels: the issue is still drafted and created, without
`ai-ready` and without the gate-skip offer, and you say so in one sentence.

## Steps

1. **Dump.** Let your human partner talk. Until they are done (they say
   so, or the dump reads complete), answer only with a brief
   acknowledgement, no questions. If they invoked you with nothing to say
   yet, ask what they want done.
2. **Repo.** If they named one, use it; a bare name belongs to
   `backlog.owner`. Otherwise list the repos of `backlog.owner`, rank them
   by fit with the dump, and confirm the best match by name
   ("<repo>, right?"). Then read that repo's
   `.superpowers.json` on its default branch:
   - `"factory": true`, a `"profile"` that is a key of `profiles`, and
     the name matches no `exclude` glob → opted in;
   - anything else (missing file included, or an owner other than
     `backlog.owner`, which the foreman never sees) → say in one sentence
     that the repo is not opted in, so the issue will not get `ai-ready`.
     Go on.
3. **Light context.** Read the repo's README and `CLAUDE.md` or
   `AGENTS.md` (skip what is missing), enough to use the project's own
   words. No code reading. Search the repo's open issues
   two or three times, each with different key terms from the dump
   (e.g. the feature noun and the visible symptom), before deciding there
   is no duplicate. If one looks like the same thing, give its number and
   title and ask "same thing, or new?". On "same", offer to add the dump,
   summarized in English, as a comment on that issue instead. If they
   accept, comment, say the number, and stop. If that issue carries
   `ai-in-progress`, do not offer: say the factory owns it, so a comment
   there counts as plan feedback or a `needs-human` answer, and let your
   human partner decide.
4. **Gaps.** Ask only about what is still missing, one question at a time,
   at most six questions in all, in this order:
   1. goal: why this matters;
   2. expected behavior: what changes for the user;
   3. acceptance criteria: how we know it is done;
   4. out of scope;
   5. constraints: migration, production data, secrets, deadline.

   Ask *what* and *why*, never *how*: no questions about implementation.
   When your human partner states a decision, record it. Its reason is
   only what they said or confirmed: if they gave none, ask why (it counts
   toward the six) or record the decision without a reason.
   Never supply a reason yourself. A question they cannot or will not
   answer becomes an open question.
   Any material point still unclear when the questions run out (goal,
   expected behavior, acceptance criteria, or a constraint) is recorded as
   an open question too, even if it was never asked, so the issue does not
   get `ai-ready`.
   The repo confirmation, the duplicate check, the gate-skip offer and the
   read-back do not count toward the six.
5. **Gate skip offer.** Offer `plan-gate:skip` only when all of these
   hold:
   - the repo is opted in;
   - the task is small and every point is decided (no open questions);
   - nothing in it touches a migration, auth or permissions,
     payments or billing, infra or deploy, CI config, or secrets,
     and nothing in it deletes data;
   - the resolved `allowGateSkip` is `true`: the repo's
     `.superpowers.json` `allowGateSkip` if set, else
     `profiles.<profile>.allowGateSkip` in `factory.json`, where
     `<profile>` is the repo's `"profile"`; else `false`.

   Ask once, in one sentence: skip the plan approval for this one? Add
   the label only after your human partner says yes. The factory re-checks
   every trigger when it runs.
6. **Read back and create.** Read back title, repo, labels and each
   decision in a few words (decisions bind the run), and wait for a yes
   or a correction. After a correction, apply it, recompute opt-in, open
   questions and gate-skip eligibility (an earlier yes to skip no longer
   holds if a trigger appeared or the repo changed), and read back again.
   Create the issue only on a yes, and say its number. Labels:
   - `ai-ready` only when there are no open questions and the repo is
     opted in;
   - `plan-gate:skip` only on their yes in step 5.

   Fetch the created issue and check its labels. If one is missing (it
   may not exist in the repo), say which; do not create labels. With open questions,
   say the issue waits without `ai-ready`: your human partner answers in
   the issue, then adds `ai-ready` themselves.

If no tool can reach GitHub, say so and give the title and body as text to
paste.

## Issue format

Title: short and imperative, in English. Body: the marker line first, then
these sections in this order:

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

- `## Context`: what exists today, in the project's words; related issues
  by number.
- `## Acceptance criteria`: checkable bullets.
- `## Decisions`: one bullet per decision your human partner took,
  written as "<decision> — because <reason>" when they gave or confirmed
  a reason, else just "<decision>". The factory treats these as
  answers it must not re-ask, and objects only when one is wrong.
- `## Open questions`: the questions left unanswered, one bullet each.
- Omit any section that would be empty. Never fill one with a placeholder.
- Write only what your human partner said or confirmed. No invented
  requirements or reasons, no implementation plan.
- The team and the worker read the issue.
  Never write "your human partner" in the issue: write plainly
  ("<name> wants X" → "X").

## Adapter: GitHub MCP

When GitHub connector tools are available (the Claude app), use them. Tool
names are hints; the server may rename them.

| Operation | Tool (e.g.) | Notes |
|---|---|---|
| List repos | `search_repositories` | Query `org:<owner>` (`user:<owner>` for a personal account). |
| Read a file | `get_file_contents` | Owner, repo, path; no ref reads the default branch. Not found means missing. |
| Search issues | `search_issues` | Query `repo:<owner>/<repo> is:open <words>`. |
| Create an issue with labels | `issue_write` | Method create: title, body, labels. Check it with `issue_read`. |
| Comment on an issue | `add_issue_comment` | Owner, repo, issue number, body. |

## Adapter: gh

When a shell with `gh` is available (Claude Code), use it. Write bodies to
a temporary file.

- **List repos:** `gh repo list <owner> --json name,description,pushedAt --limit 200`
- **Read a file:** `gh api repos/<owner>/<repo>/contents/<path> --jq .content | base64 -d`
  (a 404 means missing)
- **Search issues:** `gh search issues --repo <owner>/<repo> --state open <words>`
- **Create an issue with labels:**
  `gh issue create --repo <owner>/<repo> --title "<title>" --body-file <file> --label <label>`,
  one `--label` per label and none when no label applies. Check it with
  `gh issue view <n> --repo <owner>/<repo> --json labels`. If
  `gh issue create` fails on a missing label, say which label, create the
  issue without it, and tell your human partner.
- **Comment on an issue:** `gh issue comment <n> --repo <owner>/<repo> --body-file <file>`
