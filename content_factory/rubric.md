# Script rubric

The lenses of the editor score each criterion from 1 to 5. The editor gives the final scores. A score needs evidence: a quote from
the script, with the line or section.

## Exit conditions for the verdict ACCEPT

The editor writes ACCEPT only when all three conditions are true:

1. Each criterion has a score of **4 or more**.
2. There are **no must-fix items**.
3. The fact checker reports **0 unverified claims** and **0 failed code examples**.

## Criteria

| # | Criterion | Owner | 1 (fail) | 3 (average) | 5 (target) |
|---|---|---|---|---|---|
| 1 | **Only-Grigory test** | `lens-generic-detector` | Any AI or any creator can write this script | Some personal lines, but they are decoration | The main argument depends on stories, numbers or opinions from `creator/knowledge.md` |
| 2 | **Viewer need** | `lens-busy-viewer` | No clear viewer problem | A real problem, but in the creator's words | Starts from a real viewer problem, in the viewer's words (`demand.md` quotes) |
| 3 | **Hook** | `lens-busy-viewer` | Starts with a greeting or a definition | Says the topic, gives no reason to stay | The first 30 seconds give a concrete stake and a promise that the video keeps |
| 4 | **Depth and correctness** | `lens-senior-engineer` | Errors, or the level of an introduction page | Correct, but the same as the docs | Correct, and shows what the docs do not say: limits, failure modes, trade-offs |
| 5 | **Position** | `lens-senior-engineer` | No opinion | An opinion that all people agree with | A clear claim that a competent person can disagree with, with reasons |
| 6 | **Pace** | `lens-busy-viewer` | Long sections with no change | Some slow parts | No section in which a busy viewer leaves. Each section gives a reason to continue |
| 7 | **Voice** | `lens-generic-detector` | Sounds like AI text | Neutral, no character | Sounds like the voice samples in `charter.md` |
| 8 | **Usefulness** | `lens-senior-engineer` | Nothing to do after the video | General advice | The viewer can do a specific thing on Monday morning |

## Finding types

- **must-fix:** the script cannot be accepted with this problem. The copywriter repairs it, or disputes it to the producer.
- **could-fix:** an improvement. The copywriter can decline it.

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
