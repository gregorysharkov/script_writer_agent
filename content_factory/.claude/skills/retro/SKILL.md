---
name: retro
description: Reads the creator's feedback, the verdicts and the contracts of finished episodes, and proposes changes to the node charters, the rubric and the channel charter. Use after 2 or 3 finished episodes.
disable-model-invocation: true
---

# Retro: make the network better

The input is the difference between what the network accepted and what the
creator wanted. The output is a change to the rules, approved by the creator.

## Procedure

1. **Collect.** For each folder in `episodes/` that has a `feedback.md`, read
   `feedback.md`, `handoff.md`, `state.md`, `questions.md`, the last
   `verdict_v<N>.md`, all `dispute_v<N>.md` files, and the contracts that were
   returned. Read `CHANGELOG.md`, if it exists, to see which episodes an
   earlier retro used.
2. **Find where the network was wrong.** Make this table:

   | Episode | Editor verdict | Producer decision | Creator verdict | Reason codes | Which node could have found it? |

   | What happened | Where the gap is |
   |---|---|
   | The creator found a problem that the editor accepted | `rubric.md`, the editor, or a lens |
   | The editor found it, and many versions did not repair it | The copywriter, or the interview |
   | The producer answered a question, and the creator later disagreed | The producer guessed. This is serious: examine `questions.md` |
   | The creator won a dispute against the editor | The editor or a lens is too strict, or `charter.md` is not clear |
   | The creator overruled the challenger, and the episode was good | The challenger is too strict |
   | A contract was returned 3 or more times | The criteria of the contract were not clear |
   | A node did not consult a node that had the answer | The charter of that node |

3. **Find patterns.** A pattern is the same gap in 2 or more episodes. One
   occurrence is not a pattern. Record it, and do not act on it.
4. **Propose changes.** For each pattern, propose the smallest change that
   prevents it. Show each proposal as a before / after text, with the evidence.

   | Reason code | Usual location of the change |
   |---|---|
   | `GENERIC` | `rubric.md` (generic text markers), `lens-generic-detector`, the interview follow-up rule |
   | `NOT-ME` | `charter.md` (voice samples, opinions) |
   | `WRONG-VIEWER` | `charter.md` (viewer), `audience-analyst` |
   | `SHALLOW`, `WRONG` | `lens-senior-engineer`, `researcher` |
   | `BORING`, `TOO-LONG` | `lens-busy-viewer`, `copywriter` |
   | The same edit by hand | A new line in the quality bar of `copywriter` |

5. **Ask for approval.** The creator approves, changes or rejects each
   proposal. Apply only the approved proposals.
6. **Record.** Add an entry to `CHANGELOG.md`:

   ```markdown
   ## <date>
   Episodes used: <slugs>
   | File | Change | Evidence |
   Rejected proposals: ...
   ```

## The trust record

At the end, report to the creator:

- In how many episodes did he approve, with no changes, a script that the
  network accepted?
- How many questions did the producer ask him in each episode? This number
  must decrease as `creator/knowledge.md` grows.
- How many of the producer's own answers did he later correct?

When the network and the creator agree in 8 of the last 10 episodes, tell him
that he can examine a sample of the scripts and not each one. Do not make this
change yourself.

## Rules

- Change intents and quality bars. Do not add procedures. If a proposal tells
  a node which steps to do in which order, write it again as a criterion.
- Do not remove a rule because of one episode.
- Do not add a rule that repeats an existing rule. Make the existing rule sharper.
- If a charter becomes longer than approximately 150 lines, propose to merge
  or delete rules.
- Never change the thresholds in `rubric.md` to make the scores better.
