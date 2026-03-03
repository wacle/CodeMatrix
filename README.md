# CodeMatrix

## GitHub Copilot Premium Requests

GitHub Copilot measures usage through a combination of licenses and monthly usage tracking. Some features consume **premium requests**, which give access to advanced models and additional AI capabilities.

### What Are Premium Requests?

A **request** is any interaction where you ask Copilot to do something—generating code, answering a question, or triggering a response. A **premium request** is a request that uses advanced processing power, such as more capable models or agentic features.

### Features That Consume Premium Requests

| Feature | Premium Request Consumption | SKU |
|---|---|---|
| **Copilot Chat** (ask, edit, agent, plan modes in IDE) | 1 premium request per prompt × model multiplier | Copilot premium requests |
| **Copilot CLI** | 1 premium request per prompt × model multiplier | Copilot premium requests |
| **Copilot Code Review** | 1 premium request per review (PR or IDE) | Copilot premium requests |
| **Copilot Coding Agent** | 1 premium request per session × model multiplier; plus 1 per real-time steering comment | Copilot coding agent premium requests |
| **Copilot Spaces** | 1 premium request per prompt × model multiplier | Copilot premium requests |
| **Spark app creation** | 4 premium requests per prompt (fixed rate) | Spark premium requests |
| **OpenAI Codex VS Code integration** (preview) | 1 premium request per prompt × model multiplier | Copilot premium requests |
| **Third-party coding agents** (preview) | 1 premium request per prompt | Copilot premium requests |

### What Does NOT Count as a Premium Request

- **Inline code completions** using included models (GPT-5 mini, GPT-4.1, GPT-4o) on paid plans do **not** consume premium requests and remain unlimited.
- On paid plans, chat interactions using the included models also do not count as premium requests.

### Model Multipliers

Each model carries a multiplier that scales how many premium requests a single interaction consumes. Examples:

- **GPT-5 mini, GPT-4.1, GPT-4o** — 0× on paid plans (included; no premium requests consumed)
- **Claude Sonnet 4** — 1× (1 premium request per interaction)
- **Claude Opus 4.5** — 3× (3 premium requests per interaction)
- Higher-complexity or reasoning models may carry larger multipliers (e.g., 5× or 20×)

> **Tip:** Using auto model selection in Copilot Chat in VS Code gives a 10% multiplier discount on paid plans.

### Monthly Premium Request Allowances by Plan

| Plan | Premium Requests / Month |
|---|---|
| **Copilot Free** | 50 |
| **Copilot Pro** | 300 |
| **Copilot Pro+** | 1,500 |
| **Copilot Business** | 300 per user |
| **Copilot Enterprise** | 1,000 per user |

Allowances reset on the **1st of each month at 00:00:00 UTC**. Unused requests do not carry over.

### What Happens When You Exceed Your Allowance

- On **paid plans**, you can still use Copilot with the included models for the remainder of the month.
- If you need more premium requests, you can set a spending budget or upgrade your plan.
- On **Copilot Free**, no additional premium requests are available — upgrade to a paid plan to get more.

### SKU Categories (from November 1, 2025)

Premium requests are tracked in three dedicated SKUs for more granular cost visibility:

1. **Copilot premium requests** — Chat, CLI, Code Review, Extensions, and Spaces
2. **Spark premium requests** — Spark app creation
3. **Copilot coding agent premium requests** — Copilot coding agent sessions

### References

- [GitHub Copilot premium requests](https://docs.github.com/en/billing/concepts/product-billing/github-copilot-premium-requests)
- [Requests in GitHub Copilot](https://docs.github.com/en/copilot/concepts/billing/copilot-requests)
- [Plans for GitHub Copilot](https://docs.github.com/en/copilot/about-github-copilot/subscription-plans-for-github-copilot)
