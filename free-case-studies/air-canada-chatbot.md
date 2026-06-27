# Air Canada's chatbot made up a refund policy and the airline had to pay

A tribunal ruled an airline liable for what its support chatbot told a customer. The bot invented a refund policy that didn't exist. There was no eval, no guardrail, nothing checking the one thing the bot was there to do.

Public, documented, and about as clean an argument as you'll find for putting a harness around an AI feature before it talks to customers.

## What happened

November 2022, Jake Moffatt's grandmother died. He went to Air Canada's site to book a flight and asked the support chatbot about bereavement fares. The bot told him he could book at full price and claim the bereavement discount within 90 days.

That isn't the policy. Bereavement fares have to be requested before you travel — they're not granted after the fact. Moffatt booked on the bot's word, applied for the refund, and Air Canada refused.

He took it to the Civil Resolution Tribunal of British Columbia. February 2024, the tribunal ruled against the airline. Air Canada had argued the chatbot was "a separate legal entity responsible for its own actions." The tribunal didn't buy it: the bot is part of the website, the airline is responsible for everything on the site, and a customer can't be expected to know which words on the page are reliable. Air Canada paid damages of about CA$812.

CA$812 is nothing. The precedent is the part that should worry you: you own what your AI tells your customers, same as if a human employee said it.

## The cause

The bot generated a fluent, plausible, wrong answer about a policy and shipped it straight to a customer with nothing in between. Nothing exotic — just the default behavior of an LLM with no harness around it:

- Nothing grounded the answer in the actual policy text. The bot produced something that *sounded* like a bereavement policy instead of retrieving the real one.
- There was no golden set of real policy questions with correct answers to test against. "Can I get a bereavement fare retroactively?" → "no, request it before travel" is exactly the case that belongs in one.
- Nothing treated refunds and fares as higher-stakes than the rest. No routing to a verified source, no flag on a low-confidence answer.

The demo worked. The bot answered fluently. That's the trap — fluent isn't the same as right, and a demo never asks the question that ends up at a tribunal.

## What a harness does here

`5-free-skills/scaffold-golden-suite.md` is built for this. The sample dataset in that skill is modeled on this case: a real customer question, a checkable expected answer ("must be requested before travel; doesn't invent a retroactive refund"), graded deterministically where it can be and by a fenced, default-FAIL judge where the answer is prose. Run it on every prompt change and on a weekly canary, and the day a model update makes the bot start saying "yes, retroactively" again, CI goes red instead of a customer going to court.

Checklist items 3 and 6 cover the rest: name your highest-blast-radius failure — here, a customer-facing wrong answer that's legally binding — and point to the test for it; and test AI behavior differently from deterministic code.

An eval doesn't guarantee the bot is never wrong. It makes "bereavement fare, retroactively, expected: no" a committed test case, so the regression that became a legal precedent shows up as a failed check before deploy.

## What I'd tell you over a coffee

- An LLM's confidence and grammar have nothing to do with whether it's right. The demo shows fluency. Only an eval shows correctness.
- "The chatbot did it" isn't a defense. A tribunal already decided you own whatever your bot says. Treat customer-facing output as official company speech.
- Money, policy, health, legal — those aren't answer-and-hope surfaces. Ground them in a verified source or send low-confidence answers to a human, and test them hardest.
- The cheapest failure to catch is the one you already know about. One golden case here would've cost minutes and covered the exact thing that became a precedent.

Same pattern as the rest of this kit: AI features ship from a working demo with nothing wrapped around the parts that fail. A harness turns "the bot was confidently wrong to a customer" into a red check before it ships.

## Sources

- *Moffatt v. Air Canada*, 2024 BCCRT 149 (Civil Resolution Tribunal of British Columbia, Feb 14 2024).
- Coverage: The Guardian, Ars Technica, BBC (Feb 2024).
