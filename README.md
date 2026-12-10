# grok-bot-content-pipeline

A template for running a **multi-agent content pipeline on [Grok Bot](https://grok.com)**: one coordinator bot receives your requests and hands work to specialist bots, each with a narrow mission, a defined input, a defined output and a quality checklist. A human approves anything that leaves the building.

I (Leonardo Russo, [@leorrusso](https://github.com/leorrusso)) run a pipeline like this every day for an AI-focused Instagram account and a YouTube channel, plus a handful of non-content specialists (training, nutrition, finance, accounting, routines, work management). This repo is the generic, sanitized version of that setup: roles, handoff format, approval gates, example skills and a worked example on a fictional topic. It contains no real posts, client content, IDs or credentials.

> Status: template / reference. Copy what is useful, rename the roles, change the brand rules.

## Why a pipeline of small agents

- **Narrow roles beat one giant prompt.** A researcher that only researches, a copywriter that only writes, a reviewer that only reviews.
- **A shared package format** (see [schemas/content-package.schema.json](schemas/content-package.schema.json)) makes every handoff explicit and diff-able.
- **Quality gates between stages** catch problems early; the reviewer can bounce work back for at most two rounds, then a human decides.
- **Human approval for side effects.** Publishing, payments and e-mail never happen without an explicit "yes" from the owner.
- **A role can be a bot or a skill.** Bots are best for roles with their own memory and long-running chats. Skills (see [skills/](skills)) are best for deterministic, repeatable procedures; in my setup the design and video-editing roles started as bots and later became skills executed by the strategist, which cut bot-to-bot chatter and usage.

## Architecture

~~~mermaid
flowchart TD
    Owner([Owner]) -->|request| Coord[Coordinator bot]

    Coord -->|delegates| IG
    Coord -->|delegates| YT
    Coord -->|delegates| Spec

    subgraph IG[Instagram pipeline]
        direction LR
        R1[Researcher] --> S1[Strategist] --> C1[Copywriter] --> D1[Designer] --> V1[Video editor] --> Q1[Reviewer]
        Q1 -. "changes requested (max 2 rounds)" .-> C1
        Q1 -. "visual fixes" .-> D1
    end

    subgraph YT[YouTube pipeline]
        direction LR
        R2[Researcher] --> W2[Writer] --> Y2[YouTube specialist]
    end

    subgraph Spec[Other specialists]
        direction LR
        PT[Personal trainer]
        NU[Nutritionist]
        FI[Finance]
        AC[Accounting]
        CR[Cron / routines]
        AT[Work manager]
    end

    Q1 --> Gate{{Owner approval gate}}
    Y2 --> Gate
    Gate -->|approved| Pub[Scheduler / publisher]
    Gate -->|rejected / edits| Coord
    Pub -->|published + link| Coord
~~~

Stage-by-stage detail lives in [docs/architecture.md](docs/architecture.md).

## Repository layout

| Path | What is in it |
| --- | --- |
| [agents/](agents) | One markdown profile per role: mission, inputs, outputs, handoff format, quality checklist |
| [schemas/](schemas) | JSON Schema for the content package passed between stages, plus a status vocabulary |
| [skills/](skills) | Example, generic skills (design, video assembly, review, approval gate, routine setup) |
| [examples/sample-run/](examples/sample-run) | A complete run on a fictional topic, one file per stage |
| [docs/](docs) | Architecture, setup guide, approval gates, conventions |

## Set it up in Grok Bot

Short version (full guide in [docs/setup.md](docs/setup.md)):

1. **Create the coordinator bot.** Paste [agents/00-coordinator.md](agents/00-coordinator.md) into its profile/instructions. Give it the delegation table and the approval rules.
2. **Create one bot per specialist you actually need.** Start small: researcher, strategist, copywriter, reviewer. Add designer, video editor and publisher when the basics are stable. Paste the matching profile from [agents/](agents) into each bot.
3. **Install the skills** you want from [skills/](skills) into the bot that executes them (for example, the strategist runs the designer and video-editor skills).
4. **Define the package.** Make every bot read and write the format in [schemas/content-package.schema.json](schemas/content-package.schema.json). A sample is in [examples/sample-run/03-content-package.yaml](examples/sample-run/03-content-package.yaml).
5. **Connect only what each role needs.** The publisher gets the scheduling connector; the trainer gets its own MCP server; nobody else gets payment or mail access.
6. **Put recurring work in one routines bot** (the Cron role) instead of in every specialist.
7. **Run the sample.** Ask the coordinator to run the fictional example end to end and check that each stage produces the file listed in [examples/sample-run/](examples/sample-run).

## Approval gates

Nothing with an external side effect happens on its own. Details and templates are in [docs/approval-gates.md](docs/approval-gates.md).

| Action | Who prepares it | Who approves | How |
| --- | --- | --- | --- |
| Publish or schedule a post | Reviewer hands the final package to the publisher | Owner | Explicit approval of the exact package, caption and time |
| Send an e-mail | Any bot drafts text; coordinator creates the draft | Owner | Draft card in the mailbox UI; the bot never sends on its own |
| Make a payment | Finance specialist prepares amount, payee, due date | Owner | Explicit "yes" per payment, with a per-payment ceiling |
| Activate an automation/workflow | Cron or the builder bot | Owner | Explicit "yes" before it goes live |
| Delete a bot, change permissions, change infrastructure | Never automatic | Owner | Always asked first |

## Conventions

- **Everything before publishing is a draft.** Stages produce files; they do not post.
- **One folder per piece of content**, named `YYYY-MM-DD-topic`, holding the package and every stage's output.
- **Do not edit a brand kit from inside a stage.** If the kit does not cover a case, flag it; do not invent a rule.
- **Obsolete versions are moved, not deleted** (`_obsolete/`).
- **Never put secrets in the package or in chat.**

## License

MIT, see [LICENSE](LICENSE). © Leonardo Russo.
