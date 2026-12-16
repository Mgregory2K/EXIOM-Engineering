# Worked example — personal expense tracker

This is an illustrative user journey, not an application built or benchmarked by EXIOM. No implementation, performance result or product claim is made.

## The problem

I want to record household expenses from my phone, find them later, and see how much I spend each month. I have a computer that is already available at home. I don't want to pay another subscription.

## The product brief

- Enter an expense with amount, date, category and optional note.
- Find past purchases by text, date or category.
- View monthly totals and export my data in a usable format.
- Use it on my phone and computer; my records must remain private.
- It should consume little when nobody is using it.
- Use existing resources where possible; no new paid services without my approval.
- Preserve records, including when the application is updated.

This is enough to start the [new-product prompt](../prompts/new-product.md). The user does not choose Python, React, a database, or a hosting arrangement. The agent should inspect available resources and ask only questions that matter, such as whether access outside the home is needed.

## What the agent might propose

A minimal local application, using a suitable existing storage and interface approach. This is only one possible proposal; an existing receipt tool might already solve the need. The agent must explain the trade-offs and how the owner safely accesses and exports records. No stack is prescribed by EXIOM.

## What the user actually does

1. Enter a sample expense.
2. Find it using a search term.
3. Confirm the monthly total and export.
4. Close and reopen the application and verify the record remains.
5. Give feedback on whether the experience is usable on the intended devices.

The design should use non-sensitive sample records for evaluation. Private financial records are not required for development or publication.

## What proof looks like

| Agreed outcome | Evidence to ask for |
|---|---|
| Expense is retained | Record persists after a normal close/reopen |
| Search and monthly totals are correct | Expected and actual results for sample data |
| Export works | File content reconciles with sample records |
| Private access | Authorized access checks appropriate to the environment |
| Responsive | Observed user-action latency on the available device |
| Low cost to exist | Measured idle memory/CPU and post-use behavior within the relevant system boundary |

No numbers are prefilled because these checks have not been executed. If the agent supplies measured values, record the environment, version, workload and limitations alongside them.

## What happens next?

If it's useful, use it. If the phone layout is awkward, say so and ask for a focused change. If idle memory is materially high, request the [existing-product prompt](../prompts/existing-product.md) against the actual baseline. If a challenger is justified, compare it against the same accepted behavior rather than choosing by language.

The user owns the result; the agent owns the engineering decision. That's the practical application of EXIOM.
