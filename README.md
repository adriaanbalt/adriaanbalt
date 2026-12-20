<div align="center">

# Hey, I'm Adriaan Balt 👋

**Forward Deploy Engineer · Applied AI for startup customers · Production agents**

NYC · startup & SMB deployments

[🌐 Website](https://www.adriaanbalt.com/) · [💼 LinkedIn](https://linkedin.com/in/adriaanbalt) · [𝕏 Twitter](https://x.com/adriaanbalt)

</div>

---

I help startup engineering teams ship **production agents** on real integrations—prototype in days, evals and traces until behavior holds, handoff so they can run it without me.

## Cora · agents on their harness

At **Cora** (Forward Deploy Engineer, contract, **Feb–Nov 2026**), I built **~20 production agents** on **their harness** for **~5 startup customers**—prompts, tools, skills, evals, and integrations. Work ran on **OpenAI models** through Cora’s platform (I owned delivery and outcomes; platform owned orchestration and provider caps). Deployed portfolio averaged **~11.4 sessions/user** and **~90% repeat usage**.

**Example agents I shipped:**

1. **Contact discovery & designation** — Gong, email, and Intercom into warehouse SQL; Slack digests; **human-approved** Salesforce writes (~**1,800** accounts in scope; **~400** verified POC writes after phased rollout).
2. **Executive business review prep** — quarterly exec-sponsor prep alerts and meeting-notes capture on CRM-backed account context.
3. **Account health scoring** — weekly health digests from CRM + warehouse fields, operator-facing Slack rollups.
4. **Renewal notice & response triage** — scheduled renewal-window agents with email/Slack follow-through.
5. **Post-call → tasks** — Gong calls into reviewed tasks and downstream workflow steps (event-triggered).

—and more.

## Also

- **WeAlign** — co-founder / tech: customer calls → prototype → RFC → production; shared rules and MCP so the team shipped from one command center.
- **[Recipe Roulette](https://www.reciperoulette.app)** — my own product on **OpenAI** (vision + chat); I operate what I ship.
- **Cursor rules, skills, and hooks** on a convention-heavy OSS repo — how I codify patterns for other engineers. [diffusers →](https://github.com/adriaanbalt/diffusers)

## How I work

I start with the customer KPI and what data is actually true. Smallest proof that moves a number, **human gates** on sends and CRM writes, phased rollout, then field signal back to product when prod surprises show up.

## Selected repos

| Repo | What it is |
|------|-----------|
| [spec-to-pr-agent](https://github.com/adriaanbalt/spec-to-pr-agent) | Spec → PR agent — multi-step planning with validation gates, convention-aware codegen, programmatic diffs, evals, CLI + dashboard |
| [repo-health-agent](https://github.com/adriaanbalt/repo-health-agent) | Production-hardened GitHub repo health scoring — deterministic scores, optional LLM explanations, fixtures, evals, CLI + dashboard |
| [diffusers](https://github.com/adriaanbalt/diffusers) | Cursor rules + skills + hooks for onboarding engineers onto a convention-heavy library (HuggingFace diffusers) |
| [ai.rules.prompts](https://github.com/adriaanbalt/ai.rules.prompts) | Reusable Cursor rules, hooks, and skills for common development workflows |

<details>
<summary><strong>Stack</strong> (when you need it)</summary>

- **App:** TypeScript / Next.js / React / Python / FastAPI / Vite
- **Data:** PostgreSQL / Neon / MotherDuck / DuckDB / BigQuery / Snowflake / pgvector
- **AI:** OpenAI in production, evals (Langfuse), MCP, Cursor rules/skills/agents
- **Integrations:** Salesforce / Slack / Gong / email / Inngest / Stripe

</details>