# Content factory: a network of autonomous nodes

This folder is a Claude Code project. It makes video scripts for the channel
with a team of autonomous agents ("nodes"). Some nodes are agents. One node is
you.

No file here gives the order of the work. Each node has an intent, owns one
product, and gets an outcome with acceptance criteria. The node decides its
own steps and continues until the criteria are met.

## Why this design

| Attempt | Design | Problem |
|---|---|---|
| `../script_writer_agent/` (Google ADK) | A fixed pipeline: research → plan → write → direct | One-shot output. The editor only checked a template |
| First version of this folder | A richer workflow with critique loops | The orchestrator held all the logic. Each agent did one task |
| This version | A network of nodes with contracts | See "Known limits" |

## The network

```
                 You (the creator)
                  │  area, answers, final veto
                  ▼
          executive-producer ──── creator/knowledge.md
           │       │       │
           ▼       ▼       ▼
   audience-    researcher   copywriter ──submits──► editor
   analyst          ▲            │                      │
       └────────────┴────────────┘              lenses + fact-checker
        nodes consult each other with contracts     (fresh context)
```

| Node | Intent | Owns |
|---|---|---|
| `executive-producer` | A video with high value for the viewer | The intent, the team, the contact with you, the final decision |
| `audience-analyst` | Know what viewers need, with evidence | Topic proposals, evidence of demand |
| `researcher` | The truth, with sources | The verified claims |
| `copywriter` | A script that a viewer watches to the end | The script |
| `editor` | Protect the quality bar | The verdict: accept or reject |
| You | Experience and taste | Your stories and opinions, the veto |

The six laws of the network are in `CLAUDE.md`. In short:

1. A node gets an outcome, not a procedure. It continues until the criteria
   are met, and stops when rounds give no progress.
2. One owner for each product. Other nodes can reject it, not edit it.
3. A node can give a task to a different node, with a small contract.
4. Only the producer speaks to you. The producer never guesses your
   experience: it answers from `creator/knowledge.md`, or it asks you.
5. No claim without a source. No "done" without evidence.
6. The editor reads only submitted versions, as a fresh reader.

## How to use

```bash
cd content_factory
claude --agent executive-producer
```

Then give the producer an area:

```
/produce feature stores in regulated industries
```

What you see, in the usual case:

1. A short list of topics with evidence of demand. You select one.
2. Questions from the producer about your experience. Your answers go to
   `creator/knowledge.md`, and the producer asks fewer questions in each new episode.
3. One sentence, the main claim, for your confirmation.
4. A script that the editor accepted, with the scores and the open
   disagreements. You approve it, or send it back with a reason code.

You can also select a teammate in the agent panel and speak to it directly.

| Command | Function |
|---|---|
| `/produce <area>` | Starts a new episode in an area |
| `/produce <episode-slug>` | Continues an episode in a new session |
| `/retro` | After 2 or 3 episodes: turns your feedback into rule changes |

## Before the first episode

1. Complete the `TODO` items in `charter.md`. The opinions and the voice
   samples are the most important.
2. `.claude/settings.json` enables agent teams for this folder. Claude Code
   asks you to trust the folder the first time.

## Files

| Path | Function |
|---|---|
| `CLAUDE.md` | The laws of the network, the contract format, the file ownership |
| `charter.md` | The channel: audience, voice, opinions (yours) |
| `rubric.md` | The quality criteria and the exit conditions |
| `creator/knowledge.md` | Your recorded answers, with IDs |
| `.claude/agents/nodes/` | One charter for each node |
| `.claude/agents/helpers/` | Helpers that a node starts for its own work |
| `.claude/skills/` | `/produce`, `/interview`, `/retro` |
| `.claude/settings.json` | Enables agent teams. Allows web search and writes in `episodes/` and `creator/` |
| `episodes/<slug>/` | All files of one episode |

## How to adjust

| You want | Change |
|---|---|
| A new node (for example: thumbnail designer) | Add a charter in `.claude/agents/nodes/` with an intent and one owned product. Add a row to the node table in `CLAUDE.md` |
| A new review lens | Copy a `lens-*` file in `helpers/`. Add it to the helper table in `editor.md` |
| A different model for a node | Add `model: <name>` to the frontmatter of its charter. A different model for the editor than for the copywriter gives more independent opinions |
| A stricter quality bar | Change the thresholds in `rubric.md` |
| More or less autonomy for the producer | Change the "Your authority" table in `executive-producer.md` |

When you change a charter, change the intent or the quality bar. Do not add a
list of steps. A list of steps changes the node back into a workflow task.

## Known limits

- **Agent teams are experimental** in Claude Code, and they use more tokens
  than one session. The feature can change.
- **A resumed session does not restore the teammates.** The state is in
  `state.md` and `contracts/`, and `/produce <slug>` starts the nodes again.
- **Without agent teams**, the nodes run as subagents. Direct messages between
  nodes are less reliable, and the producer routes the consultations.
- **This setup is not tested with a real episode.** Use the first episode to
  find which charters are not clear, and run `/retro`.

## Confidentiality

This repository is public. `creator/knowledge.md` and the episode folders
contain your answers. Do not put employer, client or colleague details in
them. To keep them out of git, add these lines to `.gitignore`:

```
content_factory/creator/knowledge.md
content_factory/episodes/*/
```
