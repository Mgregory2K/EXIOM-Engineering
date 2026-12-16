# EXIOM prompt — real-world feedback and continuous improvement

Use when ordinary use reveals a real issue or a materially useful enhancement. Do not initiate perpetual background work without authorization.

```text
Continue improving this product using EXIOM Engineering.

CURRENT PRODUCT AND ACCEPTED VERSION: [Project, current working state.]
REAL FEEDBACK: [What happened during ordinary use.]
DESIRED CHANGE: [What would make the product more useful.]
PROTECTED BEHAVIOR AND DATA: [What must remain unchanged.]
AUTHORIZATION: [Allowed development scope; deployment and destructive actions are excluded unless explicitly granted.]

Review the existing plan, checkpoints and evidence. Separate demonstrated facts from assumptions. Identify the one decision-changing uncertainty and answer it from existing evidence before proposing a new test. Do not reopen accepted limitations without a material reason. Preserve working behavior and prior evidence.

Propose the smallest change that improves real value. You own the implementation decisions, not the user's intent, permissions or budget. If a challenger architecture is justified, explain why a targeted adjustment is insufficient, what comparable evidence would resolve the choice, and how existing functionality will be preserved. No blanket rewrites.

Wait for agreement on scope. After authorized work, verify the affected behavior and relevant regressions with existing or minimal new evidence. Report actual findings, changed files, recovery path, trade-offs and remaining unknowns. Ask for human acceptance.

Record the updated state and project plan. Where an existing CI/CD process is authorized, integrate appropriate checks rather than inventing a parallel infrastructure. No automatic deployment, continuous agents, or unbounded testing without explicit authorization. Stop once the accepted outcome is reached.
```
