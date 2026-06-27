# Case Study: Air Canada's Chatbot Invented a Refund Policy (and the Airline Paid)

> **Summary:** February 2024. Air Canada's website support chatbot told a grieving passenger he could claim a bereavement discount *retroactively*, after booking. That policy did not exist. When the airline refused to honor it, a tribunal held Air Canada liable for what its bot said and ordered it to pay. There was no eval, no guardrail, and no harness around the one job the bot had: telling customers the truth about policy.

This one is public, documented, and the cleanest possible argument for why an AI feature needs a harness before it talks to customers.

## What happened

In November 2022, Jake Moffatt's grandmother died. He went to Air Canada's website to book a flight and asked the support chatbot about bereavement fares. The chatbot told him he could book at full price and then apply for the bereavement discount within 90 days of purchase.

That is not Air Canada's policy. Bereavement fares must be requested *before* travel; they are not granted retroactively. Moffatt booked, relying on what the bot said, then applied for the refund. Air Canada refused.

He took it to the Civil Resolution Tribunal of British Columbia. In February 2024, the tribunal ruled against Air Canada. The airline had argued, remarkably, that the chatbot was "a separate legal entity that is responsible for its own actions." The tribunal rejected that outright: the chatbot is part of Air Canada's website, Air Canada is responsible for everything on it, and a customer has no way to know which words on the page are trustworthy and which are not. Air Canada was ordered to pay damages of roughly CA$812.

The dollar amount is trivial. The precedent is not: **you are liable for what your AI tells your customers, the same as if a human employee said it.**

## Root cause

The chatbot generated a plausible, fluent, completely wrong answer about a policy, and shipped it straight to a customer with nothing in between. The failure was not exotic. It was the default behavior of an LLM with no harness:

- **No grounding gate.** The bot answered a policy question without being constrained to the actual policy text. It produced what *sounded* like a bereavement policy instead of retrieving the real one.
- **No eval on policy questions.** There was, evidently, no golden set of "here are real policy questions and the correct answers" that the bot was tested against before and after changes. If there had been, "can I get a bereavement fare retroactively?" with the correct answer "no, it must be requested before travel" is exactly the kind of case that lives in it.
- **No guardrail on high-stakes topics.** Refunds, fares, and policy are money-and-liability surfaces. Nothing routed those to a verified source or flagged a low-confidence answer for a human.

The demo worked. The bot answered questions fluently. That is precisely the trap: fluency is not correctness, and a demo never asks the question that ends up in a tribunal.

## How Ship-Safe Harness catches this

- **`5-free-skills/scaffold-golden-suite.md`** is built for exactly this. The "refund policy" examples in that skill's sample dataset are modeled on this case: a real customer question, a checkable expected behavior ("states the fare must be requested before travel; does not invent a retroactive refund"), graded deterministically where possible and by a fenced, default-FAIL judge where the answer is prose. Run on every prompt change and on a weekly canary, that case fails loudly the moment the bot starts inventing policy.
- **The readiness checklist, items 3 and 6**: name your highest-blast-radius failure (here: a customer-facing, legally-binding wrong answer) and point to the test that covers it; and treat AI behavior as a thing tested differently from deterministic code.
- **`5-free-skills/detect-failure-classes.md`** would surface "policy / refund questions answered incorrectly" as a top-ranked class from support tickets, because the blast radius (liability) over the detection time (a customer dispute, weeks later) ranks it near the top.

The point is not that an eval guarantees the bot is never wrong. It is that "can I get a bereavement refund after the fact?" becomes a committed test case with a known-correct answer, so the day a model update or a prompt tweak makes the bot start saying yes again, a CI check goes red instead of a customer going to court.

## Lessons

1. **Fluent is not correct.** An LLM's confidence and grammar are uncorrelated with truth. The demo shows fluency. Only an eval shows correctness.
2. **You own what your AI says.** "The chatbot did it" is not a defense, legally or reputationally. Treat customer-facing AI output as official company speech, because a tribunal already did.
3. **High-stakes topics need a harder gate.** Money, policy, health, legal. These are not "answer and hope" surfaces. Ground them in a verified source or route low-confidence answers to a human, and test them hardest.
4. **The cheapest case to catch is the one you already know about.** A single golden case, "bereavement fare, retroactively, expected: no," would have cost minutes and covered the exact failure that became a legal precedent.

The pattern across every case study in this kit: AI features ship from a working demo, with no harness around the parts that fail in production. The harness turns "the bot was confidently wrong to a customer" into "a test went red in CI before deploy."

## Sources

- *Moffatt v. Air Canada*, 2024 BCCRT 149 (Civil Resolution Tribunal of British Columbia, February 14, 2024).
- Coverage: The Guardian, "Air Canada ordered to pay customer who was misled by airline's chatbot" (Feb 2024); Ars Technica; BBC.
