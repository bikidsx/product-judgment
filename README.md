# Product Judgment

> A Kiro skill that audits any product, feature, or idea against the three pillars that decide whether building it is worth the effort.

In an era where AI lets anyone ship in days, speed is free. **Judgment is the moat.**

## Install

```bash
npx skills add bikidsx/product-judgment
```

## What it does

This skill scores your product against three pillars:

| Pillar | The question it answers |
|---|---|
| **Outcome** | Is there a specific result the user walks away with — expressible without naming any feature? |
| **Discovery to Dollar** | Can you trace, step by step, how a stranger becomes a paying customer? |
| **Repeat Value** | Is there a real reason they come back next week, beyond novelty? |

Each pillar gets a rating: **CLEAR**, **FUZZY**, or **MISSING**.

- A product that fails any of these is a demo.
- Two of three is a hobby.
- Three of three is a business.

## When to use it

Ask Kiro to run a product judgment audit whenever you want to:

- Validate a product idea before building
- Audit a feature you just shipped
- Sanity-check a PRD or pitch
- Find the weak spot in your funnel
- Figure out monetization
- Check if users will actually retain
- Answer "is this worth building?"

## Example prompts

- "Is this worth building?" followed by a description of your idea
- "Audit my product" with a link or summary
- "What's missing in my product?"
- "Will this make money?"
- "Should I keep building this or pivot?"

## How it works

1. Gathers minimum viable context about your product (what it does, who it's for, how users find it, what they pay, core action)
2. Scores each pillar as CLEAR / FUZZY / MISSING with evidence
3. Delivers a structured audit with a single highest-leverage next move

The skill is honest by design. It won't soften MISSING into FUZZY to spare feelings. A sharp friend, not a consultant.

## References

The skill includes deep-dive material and worked examples that get pulled in when you want to go deeper on a specific pillar or see how audits look on real-ish products.

## License

MIT
