# Approval gates

Side effects are reversible only until they happen. These gates are non-negotiable.

## Principles

1. **Explicit beats implied.** "Looks good" about a draft is not approval to send or publish; ask once, plainly.
2. **Approval is about the exact thing.** For a post: the final package version, caption, assets and time. For a payment: payee, amount, due date. If anything changes, ask again.
3. **A bot cannot approve for another bot.** The reviewer approving quality is not the owner approving publication.
4. **A declined or blocked action is final.** Do not retry it through another tool.
5. **Fail closed.** If in doubt, stop and ask.

## Gate 1: Publishing

- Reviewer verdict must be `approved` (or the two review rounds are exhausted and the owner has resolved the open issues).
- The coordinator sends the owner a compact approval request (template below).
- The owner replies with an explicit approval. The coordinator copies the owner's words into `approval.quote` in the package.
- Only then does the publisher schedule or publish.
- Posts already scheduled are not changed without an explicit owner request.

### Approval request template

~~~
Ready to schedule: <title>
Format: <carousel | reel | short | story | post>
When: <date, time, timezone>
Caption: <first line...> (full text in package)
Assets: <n files, preview link or path>
Review: approved on round <n>
Reply "approve" to schedule, or tell me what to change.
~~~

## Gate 2: E-mail

- Bots may research and write the text.
- The coordinator creates a **draft** (recipient, subject, body) shown as a draft card.
- The owner reviews and sends. Bots do not send.

## Gate 3: Payments

- Finance prepares: payee, amount, due date, source account, supporting document.
- The owner approves each payment explicitly.
- Keep a per-payment ceiling that only the owner can raise, for a specific payment.
- Never print account numbers, keys or tokens in chat.

## Gate 4: Automation and workflow activation

- Building a workflow is fine; **activating** it is gated.
- Recurring routines are created in the routines bot, shown to the owner, then enabled.

## Gate 5: Irreversible or sensitive changes

Always ask first: deleting bots, changing permissions, infrastructure changes, merging code that deploys to production, bulk deleting or archiving mail.

## Audit trail

The package keeps `approval` (who, when, quote) and `history` (stage, timestamp, summary), so you can answer "who approved this and when" later.
