# Deep Dive on the Three Pillars

Read this file when the user wants to go deeper on a single pillar — not for a normal audit. The main SKILL.md has everything you need for the standard flow.

---

## Pillar 1 deeper: Outcome statements that hold up

Outcomes that survive scrutiny share four properties. Use these to upgrade a fuzzy outcome statement into a clear one.

1. **Solution-agnostic.** It does not name your product, your category, or any feature. "Faster code review" is solution-agnostic. "AI-powered PR analysis" is not.

2. **Stable over time.** A good outcome is true now and was true ten years ago. "Catch bugs before they hit production" was a job in 1995. "Use generative AI" was not. Build for the stable thing; let AI be how you deliver it.

3. **Measurable, even loosely.** The user can imagine the before/after. "Cut my month-end close from 5 days to 1." "Spend 30 minutes a week on what used to take 4 hours."

4. **Tied to a real moment.** There is a specific point in the user's day, week, or month where this product gets pulled in. If you can't name that moment, the outcome isn't real to anyone yet.

### The job statement format

When the user has a fuzzy outcome, push them to fill in this template:

> When [situation], I want to [motivation], so that I can [outcome].

Example:
> When my standup starts, I want to know what changed in the codebase overnight, so that I can give my team relevant priorities.

If they can't fill it in, the outcome is not yet defined — that is the work to do.

### Functional vs emotional vs social jobs

Most products are hired for a mix:

- **Functional**: the practical task. "File my taxes."
- **Emotional**: how the user wants to feel. "Stop dreading April."
- **Social**: how they want to be seen. "Look organized to my accountant."

Strong products serve at least the functional and one of the others. If the user has only described a functional outcome, ask what feeling or social signal also matters. It often unlocks pricing power.

---

## Pillar 2 deeper: The funnel under a microscope

### Activation is the hinge

Of all five funnel stages, activation determines retention more than any other. A user who hits activation in their first session retains at multiples of one who doesn't. This is why "what is your activation event" is the single most important question in this pillar.

Activation must be:

- **Specific.** A named event. "Connected their GitHub repo and saw their first scan result."
- **Fast.** Time-to-value measured in minutes, not days, for self-serve products.
- **Unambiguous.** Either it happened or it didn't. No "kind of activated."

Common false activations to call out:
- Signed up. (Did nothing.)
- Logged in twice. (Curiosity, not value.)
- Completed onboarding. (Onboarding is not the product.)

### Pricing tied to a value metric

The strongest pricing models charge on something the user already measures, or already feels:

- Seats — the user already counts headcount.
- Usage — API calls, queries, GB stored. The user feels the meter.
- Outcomes — leads generated, dollars saved, hours back. Hard to bill on, but priceless when you can.

Pricing not tied to a value metric ("$99/mo for premium") works for some products but degrades over time, because as the user grows, your revenue does not.

### The AI-margin question

For products built on top of LLM APIs, this question is mandatory:

> What does the average active user cost you in inference, vs what they pay?

If the answer is unknown, that is a finding. If the answer is "more than they pay," that is the headline of the audit.

Free tiers in the AI era cost real money per active user. A free tier without a clear path to paid is a charity, and the runway is finite.

---

## Pillar 3 deeper: Designing for return

### The retention curve

The honest measure of repeat value is a retention curve: of users who started in week 0, what percentage are active in week 1, 2, 4, 8, 12, 26?

Three shapes to know:

- **Smile curve.** Drops then rises as winback kicks in. Healthy.
- **Flat curve above zero.** Drops to a floor and stays. This is a real product. The floor is your true product-market fit.
- **Curve to zero.** The product is a one-shot tool, regardless of what it claims to be.

If the user has any usage data at all, ask for the rough shape. If they don't, ask them to predict it. The prediction itself is informative — confidence with no data is a yellow flag.

### The Hook Model in plain English

Habit-forming products cycle users through four phases, fast:

1. **Trigger** — something cues use. External (notification, email) at first, internal (feeling, situation) eventually.
2. **Action** — the smallest behavior that delivers value. Reduce friction here ruthlessly.
3. **Reward** — value delivered, ideally with some variability. Predictable rewards become boring; pure randomness feels manipulative; the sweet spot is variable utility.
4. **Investment** — the user puts something in (data, preferences, content, social ties) that makes the next loop more valuable.

Ask the user to walk through their product's hook loop. Most can describe trigger, action, and reward. The investment phase is where most products are weak — and investment is what turns one-time use into a moat.

### The "would you be very disappointed" check

The Sean Ellis test: ask current users how they would feel if they could no longer use the product. If 40 percent or more say "very disappointed," you have meaningful product-market fit signal. Below that, you have a product some people like.

If the user has any active users at all, recommend running this. If they don't have users yet, this is a future check, not a current one — but knowing the bar is useful.

### Anti-pattern: confusing engagement with retention

A product can have high session counts and still be churning. Sessions tell you about intensity; retention tells you about loyalty. Always ask about cohort retention, not just DAUs.

A product with 1M DAU that loses 95% of its users every month is in much worse shape than a product with 10K DAU that loses 5%. Which one the user is depends on the cohort curve, not the headline number.
