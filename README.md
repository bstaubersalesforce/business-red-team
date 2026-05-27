# Business Red Team — Claude Code Skill

Eight adversarial frameworks for pressure-testing any business. Give it a company name and URL. It researches the company autonomously, runs 8 attack angles, and delivers a prioritized red team report as a self-contained HTML file.

**What makes this a skill, not a prompt:** It has output contracts per framework, a built-in framing check that refuses bad inputs, autonomous web research without asking permission, and a stopping rule before any finding can be acted on.

---

## What it produces

A dark-themed HTML report with:

| # | Framework | What it attacks |
|---|-----------|-----------------|
| 1 | Competitor War Game | Named 12-month strategy a real competitor would use against you |
| 2 | Customer Betrayal Sim | The breakup email your churned customers never sent |
| 3 | Investor Teardown | Due diligence from a skeptical VC looking for reasons to pass |
| 4 | Single Point of Failure Scan | People, tools, revenue, and supply chain dependencies |
| 5 | Market Shift Scenario | Three realistic 18-month disruptions with early warning signs |
| 6 | Pricing Pressure Test | A budget-constrained buyer's case against your pricing |
| 7 | Attack Surface Report | Synthesis — top 3 vulnerabilities, blind spot, confidence score, stopping rule |
| 8 | Salesforce Platform Moat | Specific Salesforce SKUs mapped to each vulnerability (Salesforce AEs/partners) |

Sample output: [`examples/IQVIA-IVP-sample-2026-05-27.html`](examples/IQVIA-IVP-sample-2026-05-27.html)

---

## Install

```bash
cd ~/.claude/skills
git clone https://github.com/bstaubersalesforce/business-red-team
```

That's it. Claude Code auto-discovers skills in `~/.claude/skills/`.

**Update later:**
```bash
cd ~/.claude/skills/business-red-team && git pull
```

---

## Use

In Claude Code, type `/business-red-team` or just describe your goal:

> "Run a red team on Acme Corp — https://acme.com — their product is Acme Insights at https://insights.acme.com"

Claude will ask for 4 inputs if you haven't provided them:
1. Company name
2. Company URL  
3. Product name (if different from company)
4. Product URL (if different)

Then it researches, runs all 8 frameworks, and writes the report to `~/Desktop/{CompanyName}-red-team-{YYYY-MM-DD}.html`.

---

## Ground rules enforced by the skill

- **No assumptions** — if a fact isn't sourced, it doesn't appear
- **No fabrication** — every named competitor, customer, and metric comes from a real source
- **Sourced or labeled** — every claim is `Confirmed` / `Reported` / `Estimated` / `Not found`
- **Gap callouts** — missing data appears as an explicit amber-bordered callout, never as a missing section
- **McKinsey delivery voice** — conclusion first, no hedging, quantify or qualify every claim

---

## Requirements

- [Claude Code](https://claude.ai/code) (CLI, desktop, or IDE extension)
- Web access enabled (the skill uses `WebFetch` and `WebSearch` autonomously)

---

## Framework 8 — Salesforce context

Framework 8 maps each vulnerability to specific Salesforce products and SKUs. It's designed for Salesforce AEs and ISV partners who want to turn red team findings into a sellable Salesforce opportunity. If you're not in a Salesforce context, you can ignore this section — frameworks 1–7 stand alone.

---

## License

MIT
