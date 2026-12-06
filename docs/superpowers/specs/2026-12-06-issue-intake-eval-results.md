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
