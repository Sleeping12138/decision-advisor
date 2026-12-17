# Decision Advisor

**An interactive AI skill for decisions where the answer depends on what you value.**

Should you keep taking client work or spend two months building a product? Before ranking the options, Decision Advisor asks what you can afford to lose, checks how you want to weigh the trade-offs, and looks for a path you may have missed.

The final report includes a recommendation, the strongest argument against it, and the conditions that would change it.

[Read the skill](./SKILL.md) · [Download the repository](https://github.com/Sleeping12138/decision-advisor/archive/refs/heads/main.zip) · [Try an example](#a-worked-example)

## Quick start

Decision Advisor v2.1 is a single Markdown file designed for Muse and other AI assistants that can follow skill instructions. The instructions and default responses are in Simplified Chinese. To use English, ask for English in your first message.

1. Download [SKILL.md](./SKILL.md) or clone this repository.

   ```sh
   git clone https://github.com/Sleeping12138/decision-advisor.git
   ```

2. If your assistant supports local skills, add the `decision-advisor` folder to its skills directory. Otherwise, attach `SKILL.md` to a new conversation or paste its contents into the chat.
3. Start with a real decision. For example, send this message with the file in Muse.

   > Follow the attached Decision Advisor skill for this conversation. Ask questions and write the report in English. I have six hours a week to grow my audience. Should I keep posting daily or switch to two longer posts a week? Walk me through a deep decision.

The skill requires no scripts or API keys of its own. If you attach the file in a chat, you may need to attach it again in a new conversation.

## Choose a mode

Describe your situation in your own words, or ask for a mode explicitly.

| Mode | When to use it | What you get |
| --- | --- | --- |
| Quick decision | A small, reversible choice | A 3–5 sentence answer with the main trade-off, next step, and reason to reconsider |
| Deep decision | A major commitment, conflicting goals, or a costly mistake | An interactive assessment followed by an eight-part report |
| Review | You have results from an earlier decision | A comparison of expectations and outcomes, plus one change to test next time |

## What happens before a recommendation?

For major decisions, the skill asks up to three questions per turn and waits for your answers. You can provide a range or a spending limit if an exact figure feels too personal.

1. **Confirm your circumstances.** Set the goal, time horizon, current baseline, and limits you cannot cross. An option that breaks a hard limit is excluded even if it scores well elsewhere.
2. **Confirm your priorities.** Approve weights that add up to 100%, or agree on an explicit order of priorities if numbers would be misleading. For a single goal, confirm the primary metric and keep constraints separate.
3. **Confirm the decision model.** Review the options, assumptions, evidence gaps, and comparison method in one place. The assistant waits for your approval before calculating scores or ranking options.

If a material assumption changes, the assistant revisits the affected inputs and presents an updated model for approval. You keep the final say over any action.

## A worked example

> I can earn $20,000 from client work over the next two months. My own product could earn $50,000 if it succeeds or lose $5,000 if it fails. Should I turn down the client work?

Suppose you confirm that these are net amounts, that both options cover the same two months, and that expected income is your only scoring criterion. You have no reliable estimate of the product's chances.

Once you approve the model, the assistant can calculate the **break-even probability**.

```text
($20,000 + $5,000) / ($50,000 + $5,000) ≈ 45.5%
```

The product needs roughly a 45.5% chance of success to match the expected income from client work. The calculation tells you where the decision changes. Your actual odds are still unknown.

A third option worth including in the model is to keep the contract and spend a weekend showing a prototype to potential buyers. A buyer with a budget and a purchase date gives you more useful evidence than a dozen compliments. You still need to check whether the contract leaves room for that experiment.

## Inside the report

| Section | Question it answers |
| --- | --- |
| 1. Recommendation | What should I do now, and under what conditions? |
| 2. Goals and constraints | What am I optimizing for, and what can I afford to lose? |
| 3. Options and alternatives | What happens if I do nothing? Is there a smaller or reversible option? |
| 4. Weighted comparison | Which option fits my priorities? Is the evidence strong enough to rank them? |
| 5. Expected value and opportunity cost | What could I gain, and what would I give up? |
| 6. Risks and reversal conditions | What is the strongest objection? What would change my mind? |
| 7. Action plan | What can I test first, how much can I spend, and when should I stop? |
| 8. Decision record and review | What did I expect, and when will I compare it with the outcome? |

All eight sections stay in the report. When the evidence is too weak to rank options, the relevant section explains what is missing and how to find it.

## Review a decision later

Keep the decision record from section 8. Bring it back with your results and ask:

> Compare my original assumptions with what happened. Separate what I could have known at the time from execution mistakes and random variation. What should I change next time?

The skill provides instructions for an AI assistant. It cannot enforce conversation steps in code. Web research, saved records, and reminders depend on the host assistant's capabilities and permissions. Keep private decision records out of public repositories and issues.
