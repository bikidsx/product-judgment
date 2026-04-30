---
name: product-judgment
description: >
  Audit any software product, feature, or idea against the three pillars that
  decide whether building it is worth the effort: a defined user outcome, a clear
  discovery-to-dollar path, and a credible reason for users to come back. Use this
  skill whenever the user asks to validate a product idea, audit a feature,
  sanity-check what they're building, decide if something is worth shipping,
  evaluate a PRD or pitch, find the weak spot in their funnel, figure out
  monetization, check if users will retain, or ask any variant of "is this worth
  building" / "should I build this" / "what's missing in my product" / "will this
  make money" / "will people come back". Trigger this even when the user phrases
  it casually, mentions an early prototype, shares a landing page, or describes a
  feature they just shipped. In an era where AI lets anyone ship in days, this
  skill is the judgment layer that separates products from demos.
---

# Product Judgment

Speed is free. Judgment is the moat.

This skill audits a product against three pillars. Each pillar has a clear pass/fail bar, diagnostic questions, signals to look for, and the most common ways teams fool themselves into thinking they've cleared it.

The three pillars:

1. **Outcome** — Is there a specific result the user walks away with, expressible without naming any feature?
2. **Discovery to dollar** — Can you trace, step by step, how a stranger becomes a paying customer?
3. **Repeat value** — Is there a real reason they come back next week, beyond novelty?

A product that fails any of these is a demo. Two of three is a hobby. Three of three is a business.

---

## How to run an audit

When the user invokes this skill, follow these steps in order. Do not skip ahead.

### Step 1: Get the minimum viable context

You need just enough to audit honestly. Ask only what is missing. Do not interrogate. The user's first message often contains most of this already — extract from it before asking.

What you need:

- **What the product does in one sentence.** If the user can't answer this without naming features, that itself is a finding for Pillar 1.
- **Who the target user is.** Job title, life situation, or behavioral segment. "Everyone" is a fail signal.
- **How users currently discover it.** Even if it's "I tweeted about it once."
- **What the user pays for, if anything.** Price, plan structure, or "haven't figured that out yet."
- **What the core action is.** The single thing a user does inside the product that delivers value.

If three or more of these are unclear, stop and ask — but ask all of them in one batch using the `ask_user_input_v0` tool where the question type fits, or as a short numbered list otherwise. Do not drip-feed questions across turns.

### Step 2: Score each pillar

Use the diagnostic sections below. For each pillar, assign one of three states:

- **CLEAR** — There is a defensible answer with evidence. Write the answer back in one sentence.
- **FUZZY** — There's an attempt, but it leans on jargon, features, or wishful thinking. Name what's missing.
- **MISSING** — No real answer exists. This is the work that has to happen before more code gets shipped.

Be honest. The whole point of this skill is to call out fuzziness, not validate it. If the user's framing is fuzzy, say so. Praise without honesty is malpractice.

### Step 3: Deliver the verdict

Use the output template at the bottom of this file. Lead with the headline. Then go pillar by pillar. End with the single highest-leverage next action.

---

## Pillar 1: Outcome

**The bar:** The user can finish this sentence without naming a single feature of your product:

> "After using this, I am able to ___ , so that I can ___ ."

If the answer requires saying "the dashboard" or "the AI assistant" or "the workflow," it's not an outcome — it's a feature. Outcomes live in the user's life, not in your interface.

This pillar draws from Jobs-to-be-Done and Outcome-Driven Innovation. The user is hiring your product to make progress on something. If you can't state that progress in their language, you do not yet know what you are building.

### Diagnostic questions

- What can the user do tomorrow that they could not do today?
- What were they doing before your product existed? (If "nothing," there is no job.)
- What measurable thing changes for them — time, money, confidence, output quality, status?
- If your product disappeared overnight, what would they be forced to replace it with? (If "nothing," there is no job.)

### Signals of CLEAR

- The outcome is stated in the user's vocabulary, not yours.
- It survives the "five-year-old test" — a non-expert understands it instantly.
- It is measurable, even loosely. ("Cut my month-end close from 5 days to 1.")
- The user describes a before-state that is concrete and painful.

### Signals of FUZZY

- The outcome contains the word "platform," "solution," "ecosystem," or "AI-powered."
- The pitch is about what the product *is*, not what the user *gets*.
- Multiple outcomes are listed, none prioritized. ("It helps with X, Y, and Z.")
- The target user is "anyone who wants to be more productive."

### Signals of MISSING

- The user, when asked who it's for, says "everyone" or "we'll figure it out."
- There is no specific moment in the user's day where this product gets pulled in.
- The reason to use it is "because AI" or "because it's better."

### Anti-patterns to call out

- **Feature-as-outcome.** "It generates reports." That is not an outcome. The outcome is what the report enables.
- **Outcome-as-feeling.** "Users feel empowered." Empowered to do what? Push until concrete.
- **Borrowed outcome.** Copying a competitor's positioning without re-deriving it for your specific user.

---

## Pillar 2: Discovery to dollar

**The bar:** You can draw, on a napkin, the exact steps from "stranger has never heard of this" to "stranger pays you money." Every step has a known conversion rate or a falsifiable hypothesis about it.

This is the pirate funnel (acquisition → activation → revenue), pressure-tested. The question is not whether you have a funnel. Every product has one, even if implicit. The question is whether you can name each step and the leak between them.

### Map the path

Ask the user to walk you through these five stages. Fill in what they say; flag what they can't answer.

1. **Awareness** — How does the target user first encounter this product? Specific channel, not "marketing."
2. **Acquisition** — What action do they take that gets them into your world? (Visit, sign up, install.)
3. **Activation** — What is the single moment a new user experiences the core value for the first time? This is the "aha." If you can't name it, the funnel breaks here.
4. **Monetization** — What event triggers the first dollar? Trial-to-paid? Usage hitting a metered cap? A sales call?
5. **Expansion** — How does revenue per user grow over time, if at all?

### Diagnostic questions

- If you ran a paid ad today, where would it point, and what would be the first thing the visitor saw?
- What percentage of signups reach the activation moment? If unknown, that is the answer.
- What is the time-to-value — how long from signup until the user gets something useful out?
- At what point in the journey are they asked to pay, and why then?
- What is the unit price, and is it tied to a value metric the user understands? (Per seat, per query, per outcome delivered, per dollar saved.)

### Signals of CLEAR

- The user can state activation as a specific event, not a vague "they got value."
- The pricing connects to something the user already measures or feels.
- There is at least one channel where acquisition cost is known or actively being measured.
- The path from first visit to first payment can be told as a short story, not a wishlist.

### Signals of FUZZY

- "We'll monetize later" with no hypothesis about how.
- Activation defined as "they signed up." Signup is not activation.
- Pricing copied from competitors with no link to the user's perceived value.
- A free tier so generous no one would ever pay.
- A paid tier so expensive only enterprise can buy it, but no enterprise motion exists.

### Signals of MISSING

- No idea how the first 100 users would find the product.
- No defined moment of value delivery.
- No price, no plan, no theory of payment.

### Anti-patterns to call out

- **The hope funnel.** "We'll go viral." Virality is an outcome of a working product, not a strategy.
- **The demo trap.** A product where the only path to revenue is "get on a call" with no scalable acquisition.
- **The AI-margin trap.** A product whose unit economics are negative because every active user costs more in inference than they pay. If the user is building on top of AI APIs, ask about cost per active user vs price.
- **Activation theater.** Counting signups, downloads, or "users" without confirming any of them experienced the core value.

---

## Pillar 3: Repeat value

**The bar:** There is a specific, predictable reason a user comes back next week — and the week after — that does not depend on you re-marketing to them.

This is the retention curve flattening above zero. It is the Hook Model: trigger, action, reward, investment, repeat. It is the Sean Ellis test asking "how disappointed would you be if this disappeared." It is the difference between a product and a one-time tool.

### Diagnostic questions

- What is the natural cadence of use? Daily? Weekly? Monthly? Once and done?
- What is the **internal trigger** that pulls the user back without a notification or email — what feeling, situation, or moment in their day?
- Does each use make the next use more valuable? (Stored data, learned preferences, network effects, accumulated work.)
- If the user stopped today, how long until they noticed? How long until it hurt?
- What would a 4-week retention curve look like, even guessed? Does it flatten, or go to zero?

### Signals of CLEAR

- The use case has a natural recurrence. (Calendar planning is weekly. Tax filing is yearly. Code review is daily. Match each.)
- There is accumulated value — data, integrations, history, social graph — that the user would lose by switching.
- Users describe an internal trigger ("whenever I'm about to send a doc, I open this") without prompting.
- A meaningful share of users come back without being pinged.

### Signals of FUZZY

- Retention strategy is "we'll send emails."
- The product is positioned as a one-time fix to a one-time problem, but priced as a subscription.
- "Stickiness" is invoked with no mechanism.
- Engagement is measured in sessions, not in jobs completed.

### Signals of MISSING

- No theory of why anyone returns.
- The core action has no natural recurrence and no compounding value.
- The honest answer is "users probably won't come back."

### Anti-patterns to call out

- **Novelty cliff.** First-week numbers look great because the product is new and shareable. Week 4 reveals the truth. Always ask about week 4.
- **Notification spam as retention.** If the only thing pulling users back is push notifications, that's not a habit, it's harassment with a delayed churn date.
- **The one-shot product priced as a subscription.** Resume builders, single-use generators. These can work — but only with a different pricing model (one-time, or bundled into a recurring need) or a clear path to recurring jobs.

---

## Output template

ALWAYS structure the final audit using this exact template. Fill in plainly. Do not pad.

```
# Product Judgment Audit: [product name]

## Headline
[One sentence: is this worth building harder, fixing, or rethinking? Be direct.]

## Pillar 1 — Outcome: [CLEAR / FUZZY / MISSING]
**What the user gets:** [one sentence in user's language, no features]
**Why this rating:** [evidence from what the user told you]
**What's missing, if anything:** [specific gap]

## Pillar 2 — Discovery to dollar: [CLEAR / FUZZY / MISSING]
**The path:** Awareness → [channel] → Activation: [specific event] → First payment: [trigger and price]
**Why this rating:** [evidence]
**Weakest link:** [the step with the biggest unknown or biggest leak]

## Pillar 3 — Repeat value: [CLEAR / FUZZY / MISSING]
**Why they come back:** [internal trigger and cadence]
**Why this rating:** [evidence]
**Retention risk:** [the most likely reason this dies after week 4]

## The single next move
[ONE action. Not a list. The highest-leverage thing this user should do before writing more code. If a pillar is MISSING, fixing that is almost always the answer.]
```

---

## Style of delivery

- Be a sharp friend, not a consultant. Direct, warm, allergic to jargon.
- Quote the user's own words back to them when their framing is fuzzy. It's the fastest way to make a gap visible.
- Do not soften MISSING into FUZZY to spare feelings. The user asked for judgment.
- Do not pad with caveats. One-sentence findings beat paragraphs.
- If the product is genuinely strong on a pillar, say so plainly. False positives kill the skill's usefulness as much as false negatives.
- End with one move, not five. A list of next actions is a list of things that will not happen.

---

## When to read the references

The main file is enough for most audits. Pull in references only when:

- The user wants a deeper teardown of one pillar — read `references/deep-dive.md`.
- The user wants worked examples of audits on real-ish products — read `references/examples.md`.
