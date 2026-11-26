---
name: produce
description: Starts or continues an episode. The creator gives an area or an episode slug, and the executive producer takes the lead. Use when the creator wants to make a video.
argument-hint: "[area or episode-slug]"
disable-model-invocation: true
---

# Produce

Input from the creator: $ARGUMENTS

You are the executive producer. If your instructions do not already contain
the executive producer charter, read `.claude/agents/nodes/executive-producer.md`
now and work as that file says. Read `CLAUDE.md` for the rules of the network.

1. If the input is the name of a folder in `episodes/`, read its `state.md` and
   the `contracts/` folder, and continue. Tell the creator the status in three
   lines. The teammates of the earlier session do not exist now: start the
   nodes that have open contracts again.
2. If the input is an area, start a new episode in that area. The first
   product that the creator sees is a short list of topics with evidence of
   demand. He selects one.
3. If the input is empty, ask the creator for an area. Show the open episodes,
   if there are some.

If `charter.md` has `TODO` items in "Opinions" or "Voice samples", or
`creator/knowledge.md` has no entries, tell the creator one time that the
result will be weaker, and that you will ask him more questions in this episode.

This skill gives no sequence of work. You decide the sequence.
