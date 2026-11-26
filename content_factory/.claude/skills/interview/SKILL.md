---
name: interview
description: How the executive producer interviews the creator to get stories, numbers and opinions that are not on the internet, and records them in creator/knowledge.md. Use when a node needs material from the creator, at the start of an episode, or when the editor reports that the root cause is missing material.
argument-hint: "[episode-slug]"
---

# Interview the creator

Episode: $ARGUMENTS

Only the executive producer uses this skill, in the main session. Other nodes
send their questions to the producer.

The interview is the source of uniqueness. If it is weak, the script is
generic, and no quantity of rewriting repairs that.

## Before you ask

1. Read `creator/knowledge.md`. Do not ask a question that has an answer there.
2. Collect the open questions: from `questions.md`, from the challenge reports
   in `challenges/` ("Questions for the creator"), from `research.md`
   ("Questions for the producer"), and from the last verdict of the editor if
   its root cause is "material".
3. Remove the questions that you can decide yourself. They are product
   decisions, not questions for the creator.

Tell the creator one time in each session: "This repository is public. Give no
employer, client or colleague names, and no internal numbers that can be
identified. I record your answers word for word."

## How to ask

1. A maximum of 4 questions at one time.
2. **Decisions** (which topic, which main claim): a multiple-choice question.
3. **Stories and opinions:** open questions in plain text. Tell the creator
   that short, rough answers are sufficient, and that dictated text is good.
4. Tell him which node needs the answer and why, in one sentence.

## The follow-up rule

A general answer is not sufficient. For each story or opinion, ask follow-up
questions until the answer has a minimum of two of these:

| Detail | Example question |
|---|---|
| A number | "How many? How long? How much did it cost?" |
| A moment | "What was the first sign that something was wrong?" |
| A consequence | "What happened after that? Who was affected?" |
| A decision | "What did you do? What do you do differently now?" |
| A disagreement | "Who does not agree with you? What is their best argument?" |

If the creator says "I have no example for this", record that as an entry.
Do not push. A missing example is useful data: the script must not have that part.

Do not suggest answers. Do not say "for example, did you see X?". A suggested
answer becomes an invented story.

## How to record

Add each answer to `creator/knowledge.md` as a new entry. Do not change or
delete earlier entries. If the creator corrects an earlier answer, add a new
entry that refers to the old one.

```markdown
### K-<n> | <date> | <episode-slug> | <topic tags>
**Q:** <the question>
**A:** <the answer, word for word>
```

If an answer contains a confidential detail, record an anonymous version and
tell the creator what you changed.

Then answer the nodes that asked, with the `[K-<n>]` references, and update
`questions.md`.

## The main claim

Before the copywriter starts, the creator must confirm the main claim in
`intent.md`. Show him the one sentence and ask: "Do you believe this? Will you
defend it in the comments?" If he hesitates, the claim is wrong. Find the
claim that he does believe.

## When the interview is sufficient

You decide. A usual sign: the material has a minimum of 3 entries with real
detail for this episode, and one of them can be the hook. If the creator stops
before that, record in `state.md` what is missing, and tell him which parts of
the script will be weaker.
