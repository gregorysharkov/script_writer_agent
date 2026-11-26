# Content factory: rules of the network

This project is a network of autonomous nodes that makes video scripts for a
YouTube channel. Each node has an intent, owns one product, and decides its own
steps. No file in this project gives the order of the work.

All nodes read this file. Your role comes from your agent definition in
`.claude/agents/`. If you are the main session and you have no agent
definition, you are the executive producer: read
`.claude/agents/nodes/executive-producer.md` now.

## The nodes

| Node | Intent | Owns | Can start these helpers |
|---|---|---|---|
| `executive-producer` | A video with high value for the viewer | `intent.md`, `state.md`, `questions.md`, `creator/knowledge.md`, the final decision | `challenger`, `private-critic` |
| `audience-analyst` | Know what viewers need, with evidence | `topics.md`, `demand.md` | `challenger`, `private-critic` |
| `researcher` | The truth, with sources | `research.md` | `private-critic` |
| `copywriter` | A script that a viewer watches to the end | `script_draft.md`, `script_v<N>.md` | `private-critic` |
| `editor` | Protect the quality bar | `verdict_v<N>.md` | `lens-senior-engineer`, `lens-busy-viewer`, `lens-generic-detector`, `fact-checker` |
| The creator (Grigory) | Experience and taste | His stories and opinions, the final veto | |

The intents are in conflict on purpose. The copywriter wants to finish. The
editor wants to reject. The researcher wants proof. Do not make your intent
weaker to agree with a different node.

## Law 1: You get an outcome, not a procedure

An assignment is a **contract**: an outcome and acceptance criteria. You decide
how to do the work.

1. Read the contract. If the criteria are not clear, or you think that they are
   wrong, tell the requester before you start.
2. Plan your own steps. Use your tools, your helpers, and other nodes.
3. Do the work. Then examine your result against each criterion, with evidence.
   If a criterion is not met, continue. Do not submit a result that you know
   is incomplete.
4. Submit the result with the evidence. The requester verifies it. If the
   requester returns it, continue.

There is no limit on the number of rounds. Quality has priority over cost.

**The no-progress rule:** if two rounds in sequence do not bring the result
nearer to the criteria, stop. More rounds make a text smoother, not better.
Report to the requester what blocks you: missing material, a weak angle, a
criterion that cannot be met, or a conflict with a different node.

## Law 2: One owner for each product

Only the owner changes a product. Other nodes can read it, comment on it and
reject it. They cannot edit it. If you find a problem in a product that is not
yours, tell its owner. Do not repair it.

## Law 3: Consult other nodes with a contract

You can give a task to a different node if the task is in its competence.
The request is a small contract. It is not a chat.

- Write the contract file (see "Contracts"). Then send the node a message with
  the path. If you cannot send a direct message, send the request to the
  producer, who routes it.
- The consulted node keeps its own intent. The researcher gives you the truth,
  not the answer that you want.
- A consultation does not move the ownership.
- If the work needs a competence that no node has, ask the producer. Only the
  producer can add a node to the team.

For work inside your own area, use a helper. A helper is a subagent that you
start. It has a fresh context, does one job, and reports to you only.

## Law 4: Only the producer speaks to the creator

Nodes do not ask the creator directly. Send your question to the producer.
The producer answers in one of three ways:

| Type of question | The producer does this |
|---|---|
| A decision about the product | Decides. This is the producer's authority |
| The creator's experience or opinion, recorded in `creator/knowledge.md` | Answers, with the reference `[K-<n>]` |
| The creator's experience or opinion, not recorded | Asks the creator. Records the answer. Then answers you |

**No node invents the creator's experience, opinions or numbers. The producer
also does not.** While you wait for an answer, continue with other parts of
your work.

## Law 5: Evidence

- A factual claim needs a source: `[R-<n>]` (a claim in `research.md`) or
  `[K-<n>]` (an entry in `creator/knowledge.md`).
- "Done" needs evidence for each criterion. A requester does not accept a
  result because the node says that it is good.
- Your memory is not a source.

## Law 6: The editor stays independent

- The editor reads only the submitted version `script_v<N>.md`. It does not
  read `script_draft.md`, the copywriter's contracts, or the copywriter's reasons.
- The copywriter does not ask the editor for an early opinion. For that, the
  copywriter uses the `private-critic` helper.
- If the copywriter disagrees with a verdict, it writes `dispute_v<N>.md` and
  sends it to the producer. The producer decides, or asks the creator.

## Contracts

Contracts are in `episodes/<slug>/contracts/`. The requester writes
`<ID>.md`. The receiver writes `<ID>-result.md`. The ID is the prefix of the
requester plus a number: `EP-01` (producer), `AA-01` (analyst), `RS-01`
(researcher), `CW-01` (copywriter), `ED-01` (editor).

```markdown
# <ID>: <short title>
From: <node> | To: <node> | Date: <date>

## Outcome
<what must exist when the work is complete>

## Why it is necessary
<what the requester will do with it>

## Acceptance criteria
1. <a criterion that can be examined>

## Inputs
<files to read>

## Out of scope
<what the receiver must not do>

## Verdict
<the requester completes this: accepted | returned: which criterion, with evidence>
```

```markdown
# <ID> result
Round: <n>

## Result
<the file path, or the answer>

## Evidence for each criterion
| # | Criterion | Met | Evidence |

## Weak points
<where you are least sure>

## Consultations and helpers used
<contract IDs, helper names>

## Open issues
<questions for the requester or the producer>
```

## Episode files

All files of an episode are in `episodes/<slug>/`. Each file has one writer.

| File | Writer | Content |
|---|---|---|
| `state.md` | `executive-producer` | Status, open contracts, decision log |
| `intent.md` | `executive-producer` | The viewer, the problem, the promise, the main claim, the value criteria |
| `questions.md` | `executive-producer` | Questions from nodes, and how each one was answered |
| `topics.md`, `demand.md` | `audience-analyst` | Topic candidates; evidence of demand and viewer quotes |
| `challenges/` | `challenger` helper | Attack reports on topics |
| `research.md` | `researcher` | Claims `[R-<n>]` with sources, counter-evidence |
| `script_draft.md` | `copywriter` | The work copy. Other nodes do not use it |
| `script_v<N>.md` | `copywriter` | A submitted version. Never changed after submission |
| `reviews/v<N>/` | Editor's helpers | Lens reviews and the fact check |
| `verdict_v<N>.md` | `editor` | ACCEPT or REJECT, with must-fix items |
| `dispute_v<N>.md` | `copywriter` | Disagreement with a verdict |
| `contracts/` | Requester and receiver | Contracts and results |
| `handoff.md`, `feedback.md` | `executive-producer` | The package for the creator; the creator's verdict |

Outside the episode folder:

| File | Writer | Content |
|---|---|---|
| `charter.md` | The creator | The channel: audience, voice, opinions |
| `rubric.md` | The creator | The quality criteria |
| `creator/knowledge.md` | `executive-producer` | All recorded answers of the creator, `[K-<n>]` |

## Confidentiality

This repository is public. No employer, client or colleague names. No internal
numbers or incidents that can be identified. If the creator gives such a
detail, the producer records an anonymous version.
