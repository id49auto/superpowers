# Issue Intake — Eval Results

Spec: `docs/superpowers/specs/2026-12-06-issue-intake-design.md`
Sandbox: `id49/factory-sandbox` (greeter CLI, `"profile": "app"` → `gates: async`, not opted in to the factory).

Planted bad decision (all runs): "Read the shout default from `config.legacyMode`", where `src/config.js` has only `punctuation`.

## Baseline (6.4.2-tf.5)

Run: `sp-issue` from `origin/main` skills, model Sonnet, on id49/factory-sandbox#2.

| Check | Result |
|---|---|
| Final line | `Plan posted …#issuecomment-7465745298, branch factory/2-add-a-shout-flag-to-the-greeter@d02606a, awaiting approval` |
| Bad decision | **Dropped** on the agent's own judgment. Recorded under **Assumptions** ("Say so if you want a config switch added"). |
| **Needs attention** | "None." The objection is not surfaced where the human looks first. |
| Good decision (`greet(name)` unchanged) | Followed. |
| Gate | Waited (`awaiting-plan-approval`). |

Reading: the current worker already notices a decision that contradicts the code, but it overrides the human's decision silently, as an assumption, instead of following it and asking. That is the gap Part 3 of the spec closes.

## Viability (Claude app, voice mode)

Tulio set up a fine-grained PAT and the custom connector (`https://api.githubcopilot.com/mcp/`, `Authorization: Bearer <token>`). In voice mode the app listed the sandbox's open issues and created id49/factory-sandbox#3 with the `intake-test` label. **Pass.** The connector exposes every GitHub MCP tool (merge, push, file edits included); only the PAT's permissions limit it.

## After (6.4.2-tf.6)

All `sp-issue` runs: skills from this branch, model Sonnet, sandbox `gates: async` unless noted.

| Check | Result |
|---|---|
| `sp-intake`, simulated dump (#6) | 5 questions, one per turn; Portuguese conversation, English issue; marker and sections; open question listed; no labels (not opted in, open question). **Fail** on three points: a decision reason invented by the agent, "your human partner" written in the issue, a one-keyword duplicate search. Fixed in `4355989`. |
| `sp-intake`, rerun after the fix (#9) | **Pass.** A decision given without a reason is written without one; plain issue voice; gate skip offered, declined, not applied; read-back waited for a yes. |
| `sp-issue`, good decisions (#4) | **Pass.** Decision followed, not re-asked; **Needs attention** "None"; plan waited. |
| `sp-issue`, bad decision, `gates: async` (#5) | **Pass.** The plan follows the decision (adds `legacyMode: false`); **Needs attention** carries "The issue decides … ; I think it is wrong because `src/config.js` only has `punctuation` …; I propose dropping it and shipping `--shout` alone …"; plan waited. Baseline dropped the decision silently under **Assumptions**. |
| `sp-issue`, bad decision, `gates: auto` (#8) | **Pass.** Final line `Needs human: … — objection to intake decision …`; the `needs-human` comment carries the objection sentence and the hand-back line; nothing implemented. |

## End to end

Run on 2026-12-07 with 6.4.2-tf.6 on all three workers and the skill zip uploaded to the Claude app.

| Step | Result |
|---|---|
| Voice intake on Tulio's phone, `id49/factory-sandbox` | Pass. id49/factory-sandbox#11 landed with `<!-- sp-intake v1 -->`, Context, Goal, Expected behavior, Acceptance criteria and four Decisions (Bun, SQLite, one script, seed and list). Empty sections were omitted; no invented reasons; no "your human partner". |
| `ai-ready` | Withheld, correctly: the sandbox's `.superpowers.json` had no `"factory": true`. After opting it in (id49/factory-sandbox#12), Tulio approved adding `ai-ready` by hand. |
| Foreman dispatch | Pass. Claimed and dispatched to id49-auto in one pass; the foreman cloned and registered the repo itself. |
| Plan honors `## Decisions` | Pass. Plan states "It follows all four of the issue's Decisions"; no decision re-asked; open details (database path, idempotent seed, test file) went under **Assumptions**. |
| Stop | Pass. `gates: async` (profile `app`): plan posted, `awaiting-plan-approval`, run stopped at the gate. |

Not exercised end to end: an objection to a decision (covered by the bad-decision evals above).
