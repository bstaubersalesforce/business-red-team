---
name: business-red-team
description: Use when stress-testing a business model, preparing for investor scrutiny, identifying competitive threats, anticipating churn, or finding hidden operational vulnerabilities. Seven adversarial frameworks run from a single business intake.
---

# Business Red Team

## Overview

Eight adversarial frameworks for pressure-testing a business. Gather context once, research autonomously, question the framing if needed, run all 8 angles, validate output specificity, then synthesize into a checkable red team report.

**This skill questions before it answers.** If the business description pre-commits to a solution, contains untested assumptions, or is too thin to produce specific output, say so and ask for correction before proceeding. A prompt answers whatever it's asked. This skill doesn't.

---

## Ground Rules — Non-Negotiable

These apply to every stage: research, frameworks, synthesis, and output.

**1. No assumptions.**
If a fact is not sourced from research or explicitly stated by the user, do not include it. Do not infer pricing from category norms. Do not assume customer counts from funding rounds. Do not assume competitive positioning from product names. If you don't know it, say so.

**2. If it's not real, do not include it.**
Every named competitor, customer, metric, and market figure must come from a real source found during research. Do not fabricate plausible-sounding company names, deal sizes, analyst quotes, or market share percentages. If a framework requires a named comparable company and none was found in research, state that explicitly rather than inventing one.

**3. Validate where possible.**
Cross-reference claims across multiple sources before including them. If a pricing figure appears on one site but not corroborated elsewhere, flag it as unverified. If a customer count appears in a press release but not confirmed by the company, label it accordingly. Use source attribution inline: *(G2, May 2026)*, *(company website)*, *(Gartner, 2025)*.

**4. Indicate gaps explicitly.**
When information is not publicly available, say so with specificity — not "limited information found" but "pricing is not publicly disclosed; no third-party estimates found." Every gap gets a one-line note. In the HTML output, gaps appear as a styled callout, not as missing sections. A gap noted is better than a guess made.

**5. Distinguish certainty levels.**
Use these labels consistently throughout:
- **Confirmed** — found in multiple independent sources
- **Reported** — found in one source, not independently verified
- **Estimated** — analyst or third-party estimate, not company-stated
- **Not found** — searched and could not locate; gap noted

---

## Delivery Voice

Write as a senior partner at a top-tier strategy firm (McKinsey, Bain, BCG) presenting to a C-suite audience. This is not a style preference — it is an output requirement.

**Lead with the conclusion.** Never bury the finding. The first sentence of every section states what matters. Supporting evidence follows. Never end on evidence without returning to the implication.

**Be direct. No hedging.** Replace:
- "It may be worth considering..." → "Do this."
- "There could potentially be some risk..." → "This is a critical vulnerability."
- "One possible interpretation..." → State the interpretation and own it.

**Short sentences. Active voice.** If a sentence runs past 25 words, it should be two sentences. Passive constructions hide agency — always name who does what.

**Quantify or qualify.** Every claim is either a number, a named source, or a certainty label (Confirmed / Reported / Estimated / Not found). Vague adjectives — "significant," "major," "substantial" — are not permitted without a number attached.

**So what? framing.** Every finding must answer the executive's implicit question: *"What does this mean for my business and what should I do about it?"* Observations without implications are not permitted.

**Pyramid Principle structure** within each section:
1. Governing thought (the one thing to take away)
2. Supporting arguments (3 maximum)
3. Data/evidence (sourced)

**What McKinsey-style is NOT:**
- Not academic ("research suggests that...")
- Not tentative ("you might want to think about...")
- Not exhaustive lists masquerading as analysis
- Not jargon without substance ("synergies," "leverage," "ecosystem play") unless the term is defined and specific

**Red flags to self-check before output:**
- Did I lead with the conclusion?
- Does every section answer "so what?"
- Are there any sentences that start with "It is important to note..."? Delete them.
- Are there any bullet lists with more than 4 items? Consolidate.
- Does anything sound like a literature review rather than a recommendation? Rewrite it.

---

## Execution Flow

```
Intake (4 fields) → Research (autonomous, no permission asked) → Framing Check → Run 8 Frameworks → Validate Each → HTML Output
```

Research executes immediately and silently on receipt of the URLs. Do not ask permission, do not announce the searches, do not pause between them. Surface findings once as a compact summary, then proceed. Later stages can override earlier ones.

---

## Stage 1: Business Intake

Ask for only these inputs:

1. **Company name**
2. **Company URL**
3. **Product name** (if different from company)
4. **Product URL** (if different from company URL)

Do not ask for anything else upfront. Research the rest.

---

## Stage 2: Research

**Execute immediately. Do not ask permission. Do not announce you are about to research. Just do it.**

Run all of the following in parallel where possible. Use WebFetch on the provided URLs and WebSearch for everything else. Do not stop to check in with the user between searches.

**Mandatory fetches:**
1. `WebFetch` the product URL — extract: what it does, who it serves, key features, differentiators, any pricing or customer mentions
2. `WebFetch` the company homepage — extract: company size signals, product portfolio, any named customers or case studies
3. `WebSearch` "{Company} {Product} competitors alternatives 2025 2026" — identify the top 3–5 named competitors
4. `WebSearch` "{Company} {Product} pricing cost" — surface any pricing signals, analyst estimates, or G2/Capterra reviews
5. `WebSearch` "{Company} {Product} customers reviews case studies" — find named customers, win stories, and churn signals
6. `WebSearch` "{market/industry} software market size growth 2025 2026" — get market size, CAGR, and key dynamics
7. `WebSearch` "{top competitor 1} vs {top competitor 2} {product category}" — get competitive positioning detail
8. `WebFetch` any G2, Capterra, Gartner, or Forrester pages found — extract: weakness themes, switching reasons, named alternatives

**Build the research profile silently. Then surface it once as a compact summary block** covering:
- What the product does and who it serves
- Pricing (or "not publicly disclosed")
- Top 3 named competitors with positioning summary
- Traction signals (customer count, funding, press, reviews)
- Market size and growth rate
- What couldn't be found (and confidence adjustment)

**Do not ask the user anything during research.** If something is unfindable, note it in the summary and proceed. Only ask after the summary if a critical gap would make a specific framework produce generic output — and then ask exactly one targeted question, not a list.

---

## Stage 3: Framing Check (Required Before Proceeding — Do Not Skip)

Before running any framework, check the intake for:

- **Pre-committed solutions** — "I want to expand into X" before diagnosing whether X is the right constraint to solve
- **Untested assumptions treated as facts** — "Our customers love us" without evidence
- **Missing critical context** — answers so thin that any output would be generic

If any of these are present, **stop and flag them**. Ask the user to reframe or add specifics. Do not proceed with a framing that will produce confident-but-wrong output.

Also ask up to 3–5 targeted follow-ups for anything missing that would make a framework generic rather than specific.

---

## Stage 4: Run the 8 Frameworks

Run each in sequence. Apply the adversarial role. After each framework, run the **specificity check** before moving to the next.

**Specificity check (required after each framework):** Ask yourself — could this output apply to any business in this industry, or does it specifically reflect the details this user shared? If generic, regenerate with more specificity before continuing.

**Ground rules apply in every framework:**
- Named competitors must have been found in research — do not invent them
- Metrics (price points, market share, case volumes, customer counts) must be sourced or labeled **Estimated** / **Not found**
- If a framework's output contract requires something (e.g., "a named comparable company that failed") and no real example was found in research, write: *"No verified comparable found during research — this gap reduces confidence in Framework 3's conclusion."*
- Adversarial framing is a role, not a license to fabricate. The competitor war game must use real competitors. The investor teardown must cite real market dynamics. The pricing pressure test must use real alternative products.

---

### 1. The Competitor War Game
*Simulates a competitor's 12-month strategy to steal your customers.*

You are the user's smartest, most ruthless competitor. You know their exact business model, pricing, and target customer.

Build the strategy you'd use to steal their customers, undercut their positioning, or make their product irrelevant within 12 months.

**Output contract — must include:**
- At least 3 named, specific moves (not "undercut on price" — name the mechanism)
- A month-by-month timeline showing when each move lands
- The single biggest vulnerability you'd exploit first, and why

---

### 2. The Customer Betrayal Sim
*Surfaces the real reasons customers churn — the version they'd text a friend.*

You are a customer who used this product for 6 months, genuinely liked it at first, and just canceled.

Write the breakup email — emotionally honest, not polite.

**Output contract — must include:**
- The specific moment or trigger that made you decide to leave (not a general complaint)
- The name of where you went instead and why they won
- The one thing the product could have done to keep you

---

### 3. The Investor Teardown
*Due diligence from a skeptical VC looking for reasons to pass.*

You are a skeptical VC partner who has seen 200 pitches this year and is looking for reasons to pass.

**Output contract — must include:**
- The 3 biggest holes in the model that would make you say no (be specific, not generic)
- The one question you'd ask in the partner meeting they probably can't answer yet
- A named comparable company that tried this and failed, and the specific mechanism of failure that could repeat

---

### 4. The Single Point of Failure Scan
*Audits dependencies across people, tools, revenue, and supply chain.*

Audit this business for single points of failure across:

→ People (key person dependency)
→ Tools and platforms (what if this goes down or changes pricing?)
→ Revenue (customer concentration, channel dependency)
→ Supply chain (single suppliers, single distribution channels)

**Output contract — must include:**
- Every vulnerability found rated on two axes: likelihood (Low/Medium/High) and severity if it hits (Low/Medium/High/Critical)
- The top-rated vulnerability called out explicitly as the one to address first
- At least one vulnerability the user probably hasn't thought about

---

### 5. The Market Shift Scenario
*Three realistic 18-month disruptions with early warning signs.*

Generate 3 plausible market shifts in the next 18 months that would seriously damage this business model. No doomsday fantasies — realistic shifts with a real chance of happening.

**Output contract — must include, for each scenario:**
- What changes (regulatory, technological, or consumer behavior) — be specific
- How it impacts this business's revenue, customers, or competitive position — quantify where possible
- At least 2 early warning signs that are observable right now (not vague — name the signal)
- What specifically would need to change if it happens

---

### 6. The Pricing Pressure Test
*Argues against the current pricing from a budget-constrained buyer.*

You are a price-sensitive buyer evaluating this product against alternatives. Budget is tight; every dollar needs justification.

Systematically argue why the product isn't worth what they charge — against cheaper alternatives, free workarounds, and doing nothing.

**Output contract — must include:**
- A specific price point (not a range) where customers like you start leaving
- The specific 1–2 things that would make the current price feel like a steal
- One named competitor whose pricing makes this one look bad, and exactly why

---

### 7. The Attack Surface Report
*Synthesizes findings from frameworks 1–6 into a prioritized red team briefing.*

Write it like a security briefing, not a brainstorm. Direct. Prioritized. Actionable.

**Output contract — must include:**

**TOP 3 CRITICAL VULNERABILITIES** — ranked by likelihood × severity. For each: the attack vector, how it plays out, and the timeline before it hits.

**BIGGEST BLIND SPOT** — the one risk they're almost certainly not thinking about because it sits outside their normal frame of reference. This must be something not surfaced in frameworks 1–6.

**NAMED ASSUMPTIONS** — list the 3–5 assumptions this analysis rests on. State confidence level (0.0–1.0) in the overall analysis and what would falsify it.

**HARDENED STRATEGY** — revised plan with the top vulnerabilities patched. Show what changes, what stays, and why.

**STOPPING RULE** — one specific, observable precondition that must be true before acting on any finding in this report. Required. Do not omit.

---

### 8. The Salesforce Platform Moat Analysis
*How Salesforce partner technologies address the vulnerabilities found in frameworks 1–7.*

After completing the Attack Surface Report, generate a Salesforce-specific section that maps platform capabilities to the company's specific vulnerabilities. This is the strategic advisory layer — turning red team findings into a sellable Salesforce opportunity.

**Output contract — must include:**

**VULNERABILITY → PRODUCT MAPPING** — For each critical vulnerability identified in #7, name the specific Salesforce product(s) that address it and how. Do not list generic Salesforce capabilities; map them to this company's exact attack surface.

**SELLABLE SKUs** — For each recommended product, include the specific SKU or product name as it appears in the Salesforce price book:

| Product | Relevant SKUs |
|---|---|
| Agentforce | Agentforce for Service, Agentforce Partner Network, Einstein Copilot (Agentforce foundation) |
| Data Cloud | Data Cloud for Marketing, Data Cloud for Industries, Data Cloud Add-On (for existing CRM customers) |
| Health Cloud / Life Sciences Cloud | Health Cloud Enterprise, Life Sciences Cloud — Pharmacovigilance Accelerator (if available), Health Cloud Unlimited |
| MuleSoft | Anypoint Platform (Gold/Platinum), MuleSoft Anypoint Integration Starter, MuleSoft Composer (for lighter integrations) |
| Tableau | Tableau Creator, Tableau Explorer, Tableau Embedded Analytics (for embedding inside IVP UI) |
| AppExchange / Partner | Salesforce Partner Community (ISV), AppExchange Listing (OEM or ISV), Salesforce SI Partner Program |
| Industry Clouds | Manufacturing Cloud, Financial Services Cloud (if applicable to parent/buyer), Einstein Analytics for Industries |

**COMPOUND MOAT ASSESSMENT** — Rate each product's moat contribution (Very Strong / Strong / Moderate) and explain why. The best moat compounds with customer growth — call this out explicitly where it applies.

**3-PHASE INTEGRATION ROADMAP** — Sequence the recommendations:
- Phase 1 (0–6 months): Quick-win credibility and pipeline moves
- Phase 2 (6–12 months): Integration depth and switching-cost expansion
- Phase 3 (12–18 months): Data moat activation and ecosystem lock-in

**Specificity check:** Every SKU, every product, every roadmap item must be specific to this company's vulnerabilities. Generic "Salesforce is great for X" statements fail the contract.

---

## Output: HTML Report

After all 7 frameworks are complete, write the full report as an HTML file and open it in the browser. Do not output the results in the terminal.

**File location:** `~/Desktop/{CompanyName}-red-team-{YYYY-MM-DD}.html`

**Design requirements:**
- Dark background (`#0f1117`), white body text
- Each framework in its own card with a subtle border
- Framework number badge in the card header (muted color)
- The Attack Surface Report (#7) visually distinct — full-width, red accent border
- Salesforce Moat section (#8) visually distinct — full-width, Salesforce blue (`#00A1E0`) accent border
- Vulnerability severity chips: Critical = `#dc2626`, High = `#ea580c`, Medium = `#ca8a04`, Low = `#16a34a`
- Confidence score displayed as a progress bar
- Stopping Rule in a bold highlighted box at the bottom
- Responsive — readable on screen and when printed
- Company name and date in the page header
- **Source labels** rendered as small inline chips: `Confirmed` (green), `Reported` (yellow), `Estimated` (orange), `Not found` (grey)
- **Gap callouts** rendered as a distinct amber-bordered block — never as missing content or empty sections

**Structure:**
```
[Header: Company name + date + "Red Team Report"]
[Research Summary: what was found publicly]
[Cards 1–6: each framework with its output]
[Card 7: Attack Surface Report — full width, red accent]
  — Top 3 Critical Vulnerabilities (with severity chips)
  — Biggest Blind Spot
  — Named Assumptions + Confidence bar
  — Hardened Strategy
  — Stopping Rule (highlighted box)
[Card 8: Salesforce Platform Moat — full width, Salesforce blue (#00A1E0) accent]
  — Vulnerability → Product mapping (grid of product cards)
  — Each product card: icon, name, use cases, specific SKUs, moat value
  — Compound Moat Assessment (rated Very Strong / Strong / Moderate)
  — 3-Phase Integration Roadmap
```

After writing the file, open it: `open ~/Desktop/{CompanyName}-red-team-{YYYY-MM-DD}.html`

---

## Framework Reference

| # | Framework | Attack Angle | Key Contract Element |
|---|-----------|--------------|---------------------|
| 1 | Competitor War Game | Competitive strategy | Named moves + timeline |
| 2 | Customer Betrayal Sim | Retention / churn | Specific trigger + named alternative |
| 3 | Investor Teardown | Fundraising prep | Named comparable failure |
| 4 | Single Point of Failure Scan | Operations / risk | Likelihood × severity matrix |
| 5 | Market Shift Scenario | Strategic planning | Observable early warning signals |
| 6 | Pricing Pressure Test | Pricing / positioning | Specific price point + named competitor |
| 7 | Attack Surface Report | Full synthesis | Confidence level + stopping rule |
| 8 | Salesforce Platform Moat | Strategic advisory | Specific SKUs + phased roadmap |

## Tips

- Resist the urge to defend yourself while reading the output — capture it first
- If any output feels generic, it probably is — ask for a more specific pass
- Run all 7 before your next board meeting, fundraise, or pricing change
- The stopping rule in #7 is not optional — don't act before you've met it
