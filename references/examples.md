# Worked Examples

Three sample audits across different product types. Use these to calibrate tone and rigor.

---

## Example 1: AI meeting note-taker (fuzzy)

**User input:** "I'm building an AI tool that joins your meetings and writes notes. It uses GPT to summarize and extract action items. We're targeting busy professionals."

### Audit

**Headline:** Strong category, weak differentiation. The product as described is indistinguishable from at least eight existing tools. Outcome and repeat-value are the issues, not technology.

**Pillar 1 — Outcome: FUZZY**
- What the user gets: "Meeting notes, automatically." But every competitor offers this. The real outcome — what the notes enable — is unstated.
- Why: "Busy professionals" is not a user. A salesperson logging CRM updates and a researcher capturing decisions have different jobs.
- Missing: The specific job. Is it "never lose an action item again"? "Hand off perfect context to my team"? "Replace my own note-taking entirely"? Pick one.

**Pillar 2 — Discovery to dollar: FUZZY**
- The path: Awareness via ?? → install Chrome extension → ?? → pay $20/mo
- Why: No defined acquisition channel and no defined activation event. Is activation the first meeting captured? The first action item exported to a tool the user already lives in?
- Weakest link: Activation. Capturing one meeting is not value — sending the action item to the right place is. Without an integration the user already cares about, the product is a transcript factory.

**Pillar 3 — Repeat value: FUZZY**
- Why they come back: Meetings are recurring, so cadence is built in. But the trigger is the meeting itself, not the product.
- Why: The product is parasitic on a habit the user already has. It doesn't build its own habit. The day someone stops paying, nothing breaks.
- Risk: Once Zoom or Google Meet ships native equivalents (they have or are about to), there is no switching cost.

**The single next move:** Pick one job — say, "perfect handoff to Salesforce after every customer call" — and rebuild the pitch, the activation event, and the pricing around that one user. Stop being a meeting note-taker; become the thing that makes the next step happen automatically.

---

## Example 2: Local farmers' market app (missing)

**User input:** "I want to build an app that helps people find local farmers' markets near them. There's no good way to do this right now."

### Audit

**Headline:** This is a feature, not a product. Even if it works, there is no business here unless the model changes.

**Pillar 1 — Outcome: CLEAR**
- What the user gets: "I can find a farmers' market this Saturday without three Google searches and a Facebook page."
- Why: Specific, real, easy to imagine. Bonus: easy to demo.

**Pillar 2 — Discovery to dollar: MISSING**
- The path: Awareness → install app → find market → ?? → ??
- Why: There is no "dollar." End users won't pay $5/mo to find a market they go to four times a year. Markets won't pay either, because they don't have budget.
- Weakest link: Everything after activation. There is no buyer.

**Pillar 3 — Repeat value: MISSING**
- Why they come back: Farmers' markets are weekly at best, but the question "is there one this Saturday" is answered once, then memorized.
- Why: The use case has a natural ceiling of about four queries per user per year.
- Risk: There is no risk because there is no retention to begin with.

**The single next move:** Either change who pays (community sponsorship? grocery delivery integration? tourism boards?) or change what the product does (become the marketplace, not the directory). As described, this is a weekend project, not a company.

---

## Example 3: Code review automation (clear)

**User input:** "Tool that runs on every PR and catches bugs human reviewers miss — security issues, regressions, missing tests. Sells to engineering managers at 50–500 person companies. $30 per developer per month. Plugs into GitHub."

### Audit

**Headline:** Clean across all three pillars. Build harder.

**Pillar 1 — Outcome: CLEAR**
- What the user gets: "Bugs that would have made it to production are caught before merge, without slowing my team down."
- Why: Concrete. Measurable. The before-state (post-merge incidents, tribal review knowledge, slow review queues) is universally felt.

**Pillar 2 — Discovery to dollar: CLEAR**
- The path: Awareness via dev community + content → install free tier on one repo → activation: catches a real bug in week 1 → expand to org-wide → paid above seat threshold.
- Why: Land-and-expand is well-fitted to the buyer (engineering manager) and the product (per-developer value).
- Weakest link: The activation event has to actually fire — the tool has to catch something real, fast. False-positive rate becomes the make-or-break metric.

**Pillar 3 — Repeat value: CLEAR**
- Why they come back: Cadence is daily — every PR triggers it. Internal trigger is the act of opening a PR, which is a habit the developer already has.
- Why: The product inserts itself into existing workflow, accumulates context (codebase patterns, past bugs), and has compounding value as it learns the team's conventions.
- Risk: Noise. If signal-to-noise drops, developers mute it, and dead-tool walking sets in within a quarter.

**The single next move:** Define a hard internal bar for false-positive rate (e.g., "below 10% or we don't ship it") and treat it as the single metric that gates everything else. The whole business lives or dies on this number.
