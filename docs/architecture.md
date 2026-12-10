# Architecture

## Roles and responsibilities

| Stage | Role | Produces | Hands off to |
| --- | --- | --- | --- |
| 0 | Coordinator | Delegation, status, approval requests | Any specialist |
| 1 | Researcher (IG) | Research brief with sources | Strategist |
| 2 | Strategist (IG) | Strategy brief and content package skeleton | Copywriter |
| 3 | Copywriter (IG) | Copy, caption, CTA, script | Strategist (who runs Designer and Video skills) |
| 4 | Designer (IG) | Visual assets | Video editor (for video) or Reviewer |
| 5 | Video editor (IG) | Reel/Short master and cover | Reviewer |
| 6 | Reviewer (IG) | Review verdict (approved / changes requested) | Owner gate |
| 7 | Publisher | Scheduled post and confirmation | Coordinator |

The YouTube pipeline is shorter: Researcher (YT) -> Writer (YT) -> YouTube specialist (titles, descriptions, thumbnails, upload preparation, analytics) -> Owner gate -> publish.

## Data flow

Every stage reads the **content package** and writes back to it (or to a file referenced by it). The package has a `status` field that moves forward only when the stage's checklist passes:

~~~
researching -> strategy -> copy -> design -> video -> review -> awaiting_owner -> approved -> scheduled -> published
                                   ^                     |
                                   +---- changes_requested (max 2 rounds) ----+
~~~

After two review rounds without approval, the package goes to the owner with the open issues listed. The pipeline does not loop forever.

## Routing

The coordinator routes by intent:

| Intent in the owner's message | Route |
| --- | --- |
| "Make a post about X" | Researcher -> full Instagram pipeline |
| "Make a video about X" | Researcher (YT) -> Writer (YT) -> YouTube specialist |
| "What should I train today?" | Personal trainer |
| "What should I eat / plan meals" | Nutritionist |
| "How much did I spend / what is due" | Finance |
| "Company taxes, invoices, accountant questions" | Accounting |
| "Remind me / run this every Monday" | Cron (routines) |
| "What is open / what is blocked" | Work manager |

Rules for the coordinator:

- Resolve quick things itself; delegate when the topic belongs to a specialist.
- Keep bot-to-bot exchanges short. Pass file paths and the package, not long prose.
- Never forward an owner's approval it did not receive itself. Approval is given to the coordinator (or via the approval card), and then quoted in the package.

## Roles as bots vs. roles as skills

| Use a bot when | Use a skill when |
| --- | --- |
| The role keeps long-lived memory and context | The role is a repeatable procedure with a fixed checklist |
| The owner talks to it directly | It is always run by another agent |
| It needs its own connectors | It needs the same connectors as the caller |

In practice: Researcher, Reviewer, Trainer, Finance and Accounting are bots. Designer and Video editor are good skills that the Strategist executes. See [../skills](../skills).

## Failure handling

- **Missing input:** the stage stops and writes `blocked_by` in the package; the coordinator asks the owner.
- **Checklist failure:** the stage fixes it itself before handing off; only unresolved items go forward as `open_issues`.
- **Conflicting rules:** the more specific document wins (for example, a format standard overrides a generic role profile). If still unclear, ask the owner.
