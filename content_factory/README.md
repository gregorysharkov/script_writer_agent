# Content factory (agentic loops)

This folder is a Claude Code project. It makes video scripts for the channel
with loops, not with a fixed pipeline.

The first attempt in `../script_writer_agent/` (Google ADK) ran a fixed sequence:
research → plan → write → direct. Its editor only checked that the output
followed a template. This setup changes three things:

| Old pipeline | This setup |
|---|---|
| The editor checks template compliance | Three critics score quality against `rubric.md`, each with a fresh context |
| The agent guesses missing data | The agent stops and asks you (interview, `[NEEDS-GRIGORY]` markers) |
| No one attacks the idea | A challenger tries to stop the topic before work starts |
| Facts come from model memory | A fact checker verifies each claim with search, and runs the code |
| Prompts are fixed | `/retro` turns your feedback into rule changes |

## How to use

```bash
cd content_factory
claude
```

Then, in Claude Code:

| Command | Function |
|---|---|
| `/episode <topic>` | Starts or continues an episode. Runs all loops. |
| `/interview <episode-slug>` | Runs only the clarification interview. |
| `/retro` | Reads your feedback and proposes changes to the rules. |

Before the first episode, complete the `TODO` items in `charter.md`.
The uniqueness of the scripts depends on that file and on your interview answers.

## The loops

```
topic
  │
  ▼
┌─────────────┐  KILL / REWORK   ┌──────────┐
│ 1 CHALLENGE │ ───────────────► │   you    │  (drop, new angle, or overrule)
└─────┬───────┘                  └──────────┘
      │ SURVIVES
      ▼
┌─────────────┐  open questions
│ 2 CLARIFY   │ ◄──────────────► you          (interview until the brief has no open questions)
└─────┬───────┘
      ▼
┌─────────────┐
│ 3 RESEARCH  │  sources for each claim
└─────┬───────┘
      ▼
┌─────────────┐   reviews    ┌───────────────────────────────┐
│ 4 WRITE     │ ───────────► │ 3 critics + fact checker      │
│             │ ◄─────────── │ (parallel, fresh context)     │
└─────┬───────┘   revise     └───────────────────────────────┘
      │ exit: all scores ≥ 4, no must-fix item, no unverified claim
      │ or: 3 rounds done, or no progress → escalate to you
      ▼
┌─────────────┐
│ 5 HANDOFF   │  script + scores + open disagreements → your verdict with a reason code
└─────┬───────┘
      ▼
   /retro        your verdicts change the rubric, the charter and the agent prompts
```

The main Claude Code session is the orchestrator. It follows `CLAUDE.md` and the
`episode` skill. It can send the work back to an earlier stage. For example, if
the critics find that the angle is weak, it goes back to stage 1.

## Files

| Path | Function | Who changes it |
|---|---|---|
| `charter.md` | Audience, voice, opinions, topics to avoid | You (and `/retro`, with your approval) |
| `rubric.md` | The quality criteria and thresholds | You (and `/retro`, with your approval) |
| `CLAUDE.md` | Orchestrator rules | You |
| `.claude/agents/` | One file for each agent role | You (and `/retro`, with your approval) |
| `.claude/skills/` | The `/episode`, `/interview`, `/retro` procedures | You |
| `episodes/<slug>/` | All files of one episode | The agents |
| `CHANGELOG.md` | The history of rule changes from `/retro` | `/retro` |

## How to adjust

- **Stricter or less strict quality:** change the thresholds in `rubric.md`.
- **A new critic:** copy a critic file in `.claude/agents/`, give it a new name
  and question, and add it to the critic list in `CLAUDE.md`.
- **A different model for a role:** add `model: <name>` to the frontmatter of the
  agent file. A different model for the critics than for the writer gives more
  different opinions.
- **More or fewer rounds:** change the loop limits in `CLAUDE.md`.

## Confidentiality

This repository is public. Episode files can contain your interview answers.
Do not put employer, client or colleague details in them. The interview skill
reminds you. If you want to keep episodes private, add `content_factory/episodes/*/`
to `.gitignore`.
