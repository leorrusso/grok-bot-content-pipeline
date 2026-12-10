# Setup guide (Grok Bot)

This guide assumes you can create bots, edit their instructions, install skills and connect connectors in Grok Bot.

## 1. Plan the roster

Start with the smallest useful pipeline and grow it:

1. Coordinator
2. Researcher
3. Strategist
4. Copywriter
5. Reviewer
6. (later) Designer, Video editor, Publisher
7. (optional) YouTube pipeline and other specialists

## 2. Create the bots

For each role:

1. Create a bot with the role name.
2. Paste the matching file from [../agents](../agents) as its instructions.
3. Replace the placeholders in double angle brackets, for example `<<BRAND_NAME>>`, `<<HANDLE>>`, `<<LANGUAGE>>`, `<<WORKSPACE_DIR>>`.
4. Connect only the tools that role needs (see the "Tools" section in each profile).

## 3. Give the coordinator the roster

The coordinator needs a delegation table: role name -> what it is for -> when to use it. [../agents/00-coordinator.md](../agents/00-coordinator.md) has a template. Keep it short; long tables get ignored.

## 4. Install skills

Copy a folder from [../skills](../skills) into the skill library of the bot that will run it, then edit the brand/format rules at the top of each `SKILL.md`.

## 5. Set up the working folder

Pick a workspace folder and keep one folder per content piece:

~~~
<<WORKSPACE_DIR>>/
  brand-kit/                # your tokens, templates, format standards (not in this repo)
  posts/
    2026-01-15-example-topic/
      package.yaml          # the content package
      01-research.md
      02-strategy.md
      03-copy.md
      assets/
      review.md
      _obsolete/
~~~

## 6. Wire approvals

- Publishing: the publisher bot is the only bot with the scheduling connector, and its instructions require a quoted owner approval.
- E-mail: bots write the text; the coordinator creates a draft card; the owner sends.
- Payments: only the finance bot prepares them; the owner approves each one; set a per-payment ceiling.

See [approval-gates.md](approval-gates.md).

## 7. Put recurring work in a routines bot

Digests, weekly brainstorms, monitors and reminders belong to the Cron role, not to the specialist bots. This keeps usage predictable and makes it easy to pause everything at once.

## 8. Smoke test

Ask the coordinator: "Run the sample pipeline on the topic in examples/sample-run." Check that each stage produced its file, the package status moved forward, and that the run stopped at the owner gate without publishing.
