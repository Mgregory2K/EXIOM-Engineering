# Start here — five minutes to EXIOM

You have an idea. You have access to an AI coding assistant. You don't need to know which language, framework or architecture is best to ask for a well-engineered result.

**EXIOM is a way of working, not software you install.**

## 1. Pick a real problem

Start with something useful: a searchable personal journal, a receipt organizer, a simple inventory tool, or an application you already use that consumes too many resources.

Write down:

- What do I want it to do?
- Where will I use it (phone, desktop, existing server)?
- What does a successful experience look like?
- What hardware, budget, data and permissions are available?
- What must never be lost, exposed or changed?

If you don't know a technical detail, say so. You own the outcome, not the implementation choices.

## 2. Copy the new-product prompt

Open [the new-product prompt](prompts/new-product.md), fill in the short product brief and paste the entire block into your coding agent (for example, one that can inspect a project directory, write files and run tests). Use an isolated project directory or other approved development environment. A chat assistant without execution tools can help plan, but cannot honestly claim to build or test locally.

Review the agent's proposed outcome and scope before allowing changes. Approve actual permissions; do not blindly enable every command or grant unrestricted access to your machine.

## 3. Use the result

Try the real task. Can you do the thing you wanted? Does it feel easy and responsive? Is data preserved? Would you use it again tomorrow?

Say what happened in ordinary language. You do not need to diagnose the code yourself.

## 4. Require evidence

Ask the agent to demonstrate the agreed functions and relevant resource costs, including what the application consumes when idle. Read the concise results and limitations, not necessarily the source code.

Use [the evaluation prompt](prompts/evaluate-product.md) if the first delivery lacks evidence. An AI assertion is not a test; a passing test is not automatically a good experience.

## 5. Continue only when it adds value

If you have a useful result, stop building and use it. If you identify a real problem, use [continuous improvement](prompts/continuous-improvement.md). For existing software, begin with [existing product](prompts/existing-product.md).

You do not need to build three versions every time. Competing implementations are a research or decision tool, appropriate when real evidence cannot otherwise resolve an important trade-off.

**Your first success is a useful product, not an impressive codebase.**

Next: [Practitioner guide](PRACTITIONER-GUIDE.md) | [Worked example](examples/personal-expense-tracker.md) | [Research methodology](METHODOLOGY.md)
