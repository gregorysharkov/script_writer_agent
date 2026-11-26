---
name: interview
description: Interviews the creator to collect stories, numbers and opinions that are not on the internet, and writes the episode brief. Use at stage 2 of an episode, or when critics report that a draft is generic.
argument-hint: "[episode-slug]"
---

# Interview the creator

Episode: $ARGUMENTS

The interview is the source of uniqueness of the script. A weak interview gives
a generic script, and no number of critique rounds can repair it. Run this
procedure in the main session. Subagents cannot ask the creator questions.

## Before you ask

Read, in the episode folder:

- the latest `challenge_v<N>.md` ("Questions for the creator" and the selected angle),
- `interview.md` and `brief.md`, if they exist (do not ask the same question again),
- the latest review of `critic-generic-detector`, if one exists ("Interview
  material that is not used", and findings that ask for missing material).

Read also `charter.md` ("Opinions", "Creator background").

Tell the creator one time: "This repository is public. Give no employer,
client or colleague names, and no internal numbers that can be identified. I
will record your answers word for word."

## How to ask

1. Ask in batches of a maximum of 4 questions.
2. **Decisions** (angle, viewer level, length, which claim to defend): use a
   multiple-choice question.
3. **Stories and opinions:** ask open questions in plain text. Tell the creator
   that short, rough answers are sufficient, and that dictated text is good.
4. Start with the questions from the challenger. Then ask the questions that
   are necessary to complete the brief.

## The follow-up rule

A general answer is not sufficient. For each story or opinion, ask one or more
follow-up questions until the answer has a minimum of two of these:

| Detail | Example question |
|---|---|
| A number | "How many? How long? How much did it cost?" |
| A moment | "What was the first sign that something was wrong?" |
| A consequence | "What happened after that? Who was affected?" |
| A decision | "What did you do? What do you do differently now?" |
| A disagreement | "Who does not agree with you about this? What is their best argument?" |

If the creator says "I have no example for this", record it. Do not push.
A missing example is useful data: the script must not include that part.

Do not suggest answers. Do not say "for example, did you see X?". Suggested
answers become invented stories.

## What to write

**`interview.md`:** add to the file, do not replace it.

```markdown
## Session <date>

**Q:** <question>
**A:** <the answer, word for word>
```

**`brief.md`:** write or update.

```markdown
# Brief: <slug>

## Viewer
<who, and their level>

## The viewer problem
<in the words of the viewer, if a quote exists>

## Main claim
<one sentence that a competent person can disagree with>

## Promise
<what the viewer can do after the video>

## The creator's material
| Item from interview.md | Function in the script (hook / proof / counter-example / lesson) |

## Claims that need evidence
- <for the researcher>

## Out of scope
- ...

## Open questions
- <each item that is necessary for the script and has no answer>
```

## Exit condition

The interview is complete when all of these are true:

1. "Open questions" in `brief.md` is empty.
2. "The creator's material" has a minimum of 3 items, and one of them can be the hook.
3. The creator confirms the "Main claim" sentence. Show it and ask.

If the creator stops before that, record what is missing in the decision log in
`state.md` and tell the creator that the script will be weaker in those parts.
