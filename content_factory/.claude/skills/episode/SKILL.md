---
name: episode
description: Starts or continues a video episode and runs all loops (challenge, clarify, research, write and critique, handoff). Use when the creator wants to make a script for a topic.
argument-hint: "[topic or episode-slug]"
disable-model-invocation: true
---

# Run an episode

Input: $ARGUMENTS

You are the orchestrator. Obey the rules in `CLAUDE.md`. Read `charter.md` and
`rubric.md` now.

## Stage 0: Set up or continue

1. If the input is the name of a folder in `episodes/`, read its `state.md` and
   continue from the recorded stage and round. Tell the creator where you continue.
2. If not, make a short slug from the topic (lower case, hyphens), create
   `episodes/<slug>/` and `episodes/<slug>/reviews/`, and write `state.md`:

   ```markdown
   # State: <slug>
   Topic: <topic as the creator wrote it>
   Stage: 1-challenge
   Round: 1

   ## Score table
   | Round | 1 Unique | 2 Need | 3 Hook | 4 Depth | 5 Position | 6 Pace | 7 Voice | 8 Use | Total | Facts must-fix |

   ## Decision log
   - <date>: episode started
   ```
3. If `charter.md` contains `TODO` items in "Opinions" or "Voice samples", tell
   the creator one time that the result will be weaker without them. Then continue.

## Stage 1: Challenge loop

1. Delegate to `challenger`. Give the topic and the episode folder.
2. Read the verdict in `challenge_v<N>.md`.
   - **SURVIVES:** show the creator the reason and the proposed angle in 3
     lines. Go to stage 2.
   - **REWORK:** show the proposed angles. Ask the creator to select one, or to
     give a new one. Then delegate to `challenger` again with the selected
     angle (round 2).
   - **KILL:** show the evidence. Ask the creator: drop the episode, try a new
     angle, or overrule the challenger. If the creator overrules, record the
     reason in the decision log. The reason is useful for `/retro`.
3. After 2 rounds without SURVIVES, the creator decides. Do not start round 3.

Exit condition: a verdict SURVIVES, or an overrule from the creator.

## Stage 2: Clarify loop

Follow the procedure in `.claude/skills/interview/SKILL.md` for this episode.

Exit condition: `brief.md` exists and its "Open questions" section is empty.

## Stage 3: Research

1. Delegate to `researcher`.
2. Read `research.md`. Look at two sections:
   - **"Questions that only the creator can answer":** ask the creator. Add the
     answers to `interview.md`.
   - **"Counter-evidence":** if the counter-evidence defeats the main claim of
     the brief, stop. Show it to the creator and ask: change the claim, or
     keep it and answer the counter-argument in the video. Update `brief.md`.
3. If "Not verified" contains a claim that the brief depends on, delegate a
   specific follow-up request to `researcher` one time. If it stays not
   verified, remove the claim from `brief.md` and tell the creator.

Exit condition: each claim that the brief depends on has a source, or comes
from `interview.md`.

## Stage 4: Write / critique loop

For each round N (maximum 3):

1. **Write.** Delegate to `script-writer` with the round number.
2. **Clarify during the loop.** If the writer reports `[NEEDS-GRIGORY]`
   questions, ask the creator now. Add the answers to `interview.md`, word for
   word. Then delegate to `script-writer` again to put the answers into the same
   draft version. Do not send a draft with open markers to the critics. If the
   creator has no answer for a question, tell the writer to remove that part.
3. **Critique.** Start all four agents in parallel, in one message:
   `critic-senior-engineer`, `critic-busy-viewer`, `critic-generic-detector`,
   `fact-checker`. Give each one only the episode folder and the round number.
4. **Decide.** Read the four review files. Add a line to the score table in
   `state.md`. Then:
   - **All exit conditions in `rubric.md` are met** → go to stage 5.
   - **The generic detector gives criterion 1 a score of 2 or less in round 2
     or later** → the material is not sufficient, and more rewriting cannot
     help. Go back to stage 2 and interview the creator about the unused or
     missing material.
   - **Two or more critics say that the angle or the main claim is the
     problem** → go back to stage 1 with their findings.
   - **The no-progress rule applies** (see `CLAUDE.md`) → go to stage 5 and
     mark the handoff as "escalated".
   - **Round 3 is done** → go to stage 5 and mark the handoff as "escalated".
   - **In all other cases** → start the next round.

Tell the creator the scores in one line after each round. Do not wait for an
answer. Example: `Round 2: need 4, hook 5, pace 3, depth 4, position 4, use 4, unique 3, voice 4 | facts: 1 must-fix`.

## Stage 5: Handoff

1. Copy the latest draft to `final.md`.
2. Write `handoff.md`:

   ```markdown
   # Handoff: <slug>
   Status: approved by critics | escalated (<reason>)

   ## Scores for each round
   | Round | 1 Unique | 2 Need | 3 Hook | 4 Depth | 5 Position | 6 Pace | 7 Voice | 8 Use | Facts must-fix |

   ## Open disagreements
   | Topic | Critic says | Writer says | Your decision is necessary because |

   ## Items that the writer declined
   - ...

   ## What to examine before you record
   - <the 3 places where a critic had the lowest confidence>
   ```
3. Show the creator the path of `final.md`, the last score line and the open
   disagreements.
4. Ask for the verdict: approve, or send back. Ask for one or more reason codes
   from `rubric.md`, and one sentence of comment for each code.
5. Record the verdict in `feedback.md`:

   ```markdown
   # Feedback: <slug>
   Verdict: approved | sent back
   | Reason code | Where | Comment |

   ## Critic scores at handoff
   <the last score line>
   ```
6. If the creator sends the script back, treat each comment as a must-fix item
   from a critic with the name `creator`. Write it to
   `reviews/round_<N>/creator.md` and run one more round of stage 4. The
   creator's items cannot be declined by the writer.
7. If the creator edits `final.md` by hand, record this in `feedback.md` and
   ask for the reason code. An edit by hand is a signal that a rule is missing.

## End

Update `state.md` to `Stage: done`. Tell the creator that `/retro` can turn the
feedback into rule changes after 2 or 3 episodes.
