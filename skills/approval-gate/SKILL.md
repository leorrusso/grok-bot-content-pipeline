---
name: approval-gate
description: Use before any action with an external side effect (publish, e-mail, payment, workflow activation). Builds the approval request, captures the owner's exact words, and verifies the package version.
---
# Approval Gate (example)

## Steps

1. Identify the action and the exact object (package id and version, e-mail draft, payment).
2. Send the owner a compact request. Template in [../../docs/approval-gates.md](../../docs/approval-gates.md).
3. Wait. Silence is not approval. "Looks good" about a draft is not approval to send.
4. When the owner approves, store the quote in `approval.quote`, with `approved_at` and `package_version`.
5. Before acting, verify `approval.package_version == version`. If the package changed, ask again.
6. For e-mail, create a **draft** only; the owner sends.
7. If a request is declined or blocked, stop. Do not try another route.
