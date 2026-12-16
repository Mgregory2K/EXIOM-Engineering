# EXIOM practitioner guide

This guide applies EXIOM's exploratory methodology to everyday software work. It is not proof that unrestricted implementation wins every project. Use the smallest amount of process that improves the decision.

## Who does what?

| Human owns | AI owns |
|---|---|
| Problem, desired outcomes and UX preferences | Implementation language and architecture |
| Hardware, costs, permissions and protected data | Dependencies, reuse, runtime and lifecycle choices |
| Scope approvals, deployment and deletion authority | Technical execution within permissions and agreed scope |
| Real-world acceptance and feedback | Tests, measurement, evidence, corrections and documentation |

Discretion over implementation is not discretion over permissions, security, privacy, budgets or product goals. An agent must not widen its own access, disclose private data, install unexpected software, remove existing functionality or deploy publicly without authorization.

## Define success before building

Use observable statements, not a technology stack. Specify necessary functionality and constraints that actually matter: existing device, portability, accessibility, privacy, offline operation, budget, or integration. Avoid inventing thresholds. If a numeric limit is truly important, state it; otherwise measure first and choose a sensible target with the agent.

Prioritize actual utility, not fewer lines of code, an exotic language, lowest memory at all costs, or maximum test count. A product that saves memory but becomes unusable is not better.

## Working cycle

1. **Clarify:** ask only questions that change the result or permissions. Restate the desired outcome and a minimal plan.
2. **Reuse:** inspect existing capabilities and evidence before writing. Choose a suitable implementation rather than defaulting to a fashionable stack. Consider mature existing software if it solves the problem outright; do not rebuild merely to demonstrate AI.
3. **Build:** create a small, usable implementation; keep existing data and behavior intact. Document important choices and their reasons.
4. **Evaluate:** execute meaningful acceptance checks where authorized and record what actually ran. Compare the result to the agreed outcome and relevant resource costs, noting unknowns.
5. **Use and improve:** receive real feedback. Correct the actual problem, not an imagined one. Preserve prior working versions and known limitations. Stop when the owner accepts the value.

For a nontechnical owner, the delivery must explain how to open, use, stop, recover and update the product in plain language. Human understanding of the implementation is optional; human understanding of actions and consequences is not.

## Evidence that matters

| Question | Minimum useful evidence |
|---|---|
| Does it work? | A real task or relevant test with observable expected and actual results |
| Is it responsive? | Measured latency of the user-facing action; distinguish startup, first response and completion |
| Is it light to exist? | Idle resource consumption and what remains after work finishes |
| Is it efficient to run? | Relevant workload duration, CPU/memory or other resource measurements, clearly scoped |
| Is it better? | Comparable inputs, conditions, acceptance criteria and known trade-offs, not blanket claims |
| Does it protect the user? | Relevant permissions, privacy, data integrity, recovery and regression checks |

Measure what changes the decision. Do not invent metrics, treat absent observations as zero, compare unmatched workloads as controlled tests, or count shared resources twice. Report tests not run and uncertainty. Keep user recordings, secrets, internal identifiers and other sensitive evidence private; publish only reviewed derivatives if separately authorized.

## When to consider a challenger

A second implementation is warranted when utility, latency, cost, lifecycle or reliability makes a material decision uncertain and simpler evidence or a targeted fix cannot resolve it. Compare the same outcome using representative workloads and compatible measurement boundaries. Retain both until the decision is made. Prefer a focused comparison over generating arbitrary alternatives.

STANDARD and LIGHT AF are useful research baselines but not required stages of every project. EXIOM does not mandate C or prohibit Python.

## For existing software

Start by establishing actual pain and baseline behavior. Preserve existing functionality and data; avoid broad rewrites when an incremental fix provides the same value. If a proposed architecture change cannot change the decision, do not undertake it. See [existing product](prompts/existing-product.md).

## For continuing development

User feedback → bounded change → evidence → acceptance → repeat. A CI/CD pipeline may automate checks and delivery after the owner authorizes it. Passing automation is necessary when relevant but not sufficient for UX acceptance. Do not create continuous background agents or automated deployments merely to demonstrate a methodology.

## Stop rule

When the result is useful enough and the remaining changes have no material value, stop. Record the accepted state and limitations. Ordinary use is often the most useful feedback.

See the [research case study](experiments/001-gabriel/README.md) for why these rules are grounded in both successes and failures.
