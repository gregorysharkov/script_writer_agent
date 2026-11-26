---
name: retro
description: Reads the creator's feedback and the critic reviews of finished episodes, and proposes changes to the rubric, the charter and the agent prompts. Use after 2 or 3 finished episodes.
disable-model-invocation: true
---

# Retro: learn from the feedback

This is the loop that makes the factory better with time. The input is the
difference between what the critics approved and what the creator wanted.

## Procedure

1. **Collect.** For each folder in `episodes/` that has a `feedback.md`, read
   `feedback.md`, `handoff.md`, `state.md` (decision log and score table), and
   the reviews of the last round. Read `CHANGELOG.md`, if it exists, to see
   which episodes an earlier retro used already.
2. **Compare the critics with the creator.** Make this table:

   | Episode | Critic scores at handoff | Creator verdict | Reason codes | Did a critic find the same problem? |

   A problem that the creator found and no critic found is a **gap in the
   rubric or in a critic prompt**. A problem that a critic found and the
   writer did not repair in 3 rounds is a **gap in the writer prompt or in the
   interview**.
3. **Find patterns.** A pattern is the same reason code, or the same type of
   edit by hand, in 2 or more episodes. One occurrence is not a pattern. Record
   it, and do not act on it.
4. **Look at the overrules.** If the creator overruled the challenger, and the
   episode was good, the challenger is too strict. Look at the reason.
5. **Propose changes.** For each pattern, propose the smallest change that
   prevents it:

   | Pattern | Usual location of the change |
   |---|---|
   | `GENERIC` | `rubric.md` (generic text markers), `critic-generic-detector`, interview follow-up questions |
   | `NOT-ME` | `charter.md` (voice samples, opinions) |
   | `WRONG-VIEWER` | `charter.md` (viewer) |
   | `SHALLOW`, `WRONG` | `critic-senior-engineer`, `researcher` |
   | `BORING`, `TOO-LONG` | `critic-busy-viewer`, `rubric.md` thresholds |
   | The same edit by hand | A new rule in `script-writer` |

   Show each proposal as a before / after text. Give the evidence: the episodes
   and the quotes from `feedback.md`.
6. **Ask for approval.** Ask the creator to approve, change or reject each
   proposal. Apply only the approved proposals.
7. **Record.** Add an entry to `CHANGELOG.md`:

   ```markdown
   ## <date>
   Episodes used: <slugs>
   | File | Change | Evidence |
   Rejected proposals: ...
   ```

## The agreement record

At the end, report this to the creator:

- In how many of the episodes did the creator approve with no changes a script
  that the critics approved?
- Which critic agrees most frequently with the creator? Which one least frequently?

When the critics and the creator agree in 8 of the last 10 episodes, tell the
creator that the handoff gate can change to a sample check. Do not make this
change yourself.

## Rules

- Do not remove a rule because of one episode.
- Do not add a rule that repeats a rule that exists. Make the existing rule sharper.
- Keep the agent files short. If a file becomes longer than approximately 120
  lines, propose to merge or delete rules.
- Never change the thresholds in `rubric.md` to make the scores better.
