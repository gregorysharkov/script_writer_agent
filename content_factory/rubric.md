# Script rubric

Critics score each criterion from 1 to 5. A score needs evidence: a quote from
the draft, with the line or section.

## Exit conditions for the write / critique loop

A draft is approved when all three conditions are true:

1. Each criterion has a score of **4 or more**.
2. There are **no must-fix items**.
3. The fact checker reports **0 unverified claims** and **0 failed code examples**.

## Criteria

| # | Criterion | Owner | 1 (fail) | 3 (average) | 5 (target) |
|---|---|---|---|---|---|
| 1 | **Only-Grigory test** | `critic-generic-detector` | Any AI or any creator can write this script | Some personal lines, but they are decoration | The main argument depends on stories, numbers or opinions from `interview.md` |
| 2 | **Viewer need** | `critic-busy-viewer` | No clear viewer problem | A real problem, but in the creator's words | Starts from a real viewer problem, in the viewer's words (`research.md` quotes) |
| 3 | **Hook** | `critic-busy-viewer` | Starts with a greeting or a definition | Says the topic, gives no reason to stay | The first 30 seconds give a concrete stake and a promise that the video keeps |
| 4 | **Depth and correctness** | `critic-senior-engineer` | Errors, or the level of an introduction page | Correct, but the same as the docs | Correct, and shows what the docs do not say: limits, failure modes, trade-offs |
| 5 | **Position** | `critic-senior-engineer` | No opinion | An opinion that all people agree with | A clear claim that a competent person can disagree with, with reasons |
| 6 | **Pace** | `critic-busy-viewer` | Long sections with no change | Some slow parts | No section in which a busy viewer leaves. Each section gives a reason to continue |
| 7 | **Voice** | `critic-generic-detector` | Sounds like AI text | Neutral, no character | Sounds like the voice samples in `charter.md` |
| 8 | **Usefulness** | `critic-senior-engineer` | Nothing to do after the video | General advice | The viewer can do a specific thing on Monday morning |

## Finding types

- **must-fix:** the draft cannot be approved with this problem.
- **could-fix:** an improvement. The writer can decline it.

Each finding must contain: the location, the quote, the problem, and a specific
instruction for the fix. "Make it more engaging" is not a finding.

## Generic text markers (criterion 7)

Mark each occurrence. Three or more occurrences is a must-fix item.

- "In today's world", "fast-moving", "game changer", "let's dive in", "unlock",
  "delve", "it's important to note", "in conclusion"
- Three adjectives or three items in a row with no data
- A rhetorical question followed immediately by its answer, more than two times
- A paragraph that is true for all tools ("it is scalable, flexible and robust")
- A personal story with no detail that can be verified (no number, no time, no consequence)

## Reason codes for Grigory's verdict

Used in `feedback.md`. `/retro` reads them.

| Code | Meaning |
|---|---|
| `GENERIC` | I can find this in other videos |
| `NOT-ME` | I do not speak like this, or I do not agree |
| `WRONG-VIEWER` | Too simple or too advanced for my viewer |
| `SHALLOW` | Correct, but no depth |
| `WRONG` | A technical error |
| `BORING` | Correct and deep, but I do not want to watch it |
| `TOO-LONG` | Too much text for the value |
| `GOOD` | Approved |
