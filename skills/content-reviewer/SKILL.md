---
name: content-reviewer
description: Use when reviewing a complete content package (facts, copy, design, video) and returning a verdict with issues routed to the role that owns each fix. Max two rounds.
---
# Content Reviewer (example)

## Procedure

1. Open the package and note the round number (0, 1 or 2).
2. Facts: verify each `copy` statement against `research.claims`. Missing source = issue.
3. Copy: word limits, voice, forbidden terms, CTA rules.
4. Design: text equals package; run or read the checker reports; look at the preview sheet.
5. Video: duration, captions, loudness, cover, Short export; spot-check frames.
6. Write issues as: `id`, `owner_role`, `severity`, exact location, exact fix.
7. Verdict:
   - no blockers and no majors: `approved` -> `status: awaiting_owner`
   - otherwise: `changes_requested` -> return to the strategist
   - round 2 with open blockers: `escalate_to_owner`

## Example issue

~~~yaml
- id: D1
  owner_role: designer
  severity: major
  description: "Slide 4, line 2 has 27 words; limit is 25. Cut the last clause."
  resolved: false
~~~

## Hard rules

- Do not rewrite the work; route it.
- Your approval is a quality verdict, not publication approval.
