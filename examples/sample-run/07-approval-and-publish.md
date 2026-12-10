# Owner gate and publishing

## Approval request (coordinator -> owner)

~~~
Ready to schedule: Lumen Auto-Summary carousel
Format: carousel, 6 slides
When: Fri 13 Mar 2026, 12:00 (America/Sao_Paulo)
Caption: "Auto-Summary is handy, but long notes get truncated..." (full text in package)
Assets: 6 files in posts/2026-03-13-lumen-auto-summary/assets/
Review: approved on round 2
Reply "approve" to schedule, or tell me what to change.
~~~

## Owner reply

> Approved, schedule it for Friday at noon.

The coordinator stores this in `approval.quote` with `package_version: 3`.

## Publisher

Checks: quote present, version matches, caption/assets/time identical to the package, account and timezone right. Schedules the item, writes `publish.status: scheduled` and reports back to the coordinator. If anything had changed after the approval, the publisher would have stopped and asked again.
