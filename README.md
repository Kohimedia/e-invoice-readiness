# e-Invoice Readiness

Readiness checklist that maps invoicing flow, checks master data, systems, and recordkeeping, and scores e-Invoice gaps for Malaysian businesses.

## What it does

Malaysian businesses know e-Invoicing is coming but rarely know whether their systems, data, and
processes can handle it. Gaps surface late: missing customer tax details, inconsistent item
codes, and no one owning submission. Readiness is operational.

## When to use

**Use when:**
- Preparing systems, data, and processes for e-Invoicing.
- Choosing or configuring invoicing or accounting software.
- Checking customer and supplier master data readiness.
- Planning supplier and customer onboarding for e-Invoice.

**Do not use when:**
- The user needs a tax filing, accounting policy, or eligibility ruling. Refer to a licensed tax
  agent or accountant.
- The question is personal-data handling in outreach. Use `pdpa-outreach-check`.
- The task is a vendor contract review. Use `processor-agreement-checklist`.

Trigger phrases: "are we ready for e-Invoice", "what do we need for e-Invoicing", "check our
e-Invoice readiness".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/e-invoice-readiness` | `.claude/skills/e-invoice-readiness` |
| OpenAI Codex | `~/.agents/skills/e-invoice-readiness` | `.agents/skills/e-invoice-readiness` |
| OpenCode | `~/.config/opencode/skills/e-invoice-readiness` | `.opencode/skills/e-invoice-readiness` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/e-invoice-readiness.git ~/.claude/skills/e-invoice-readiness
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/e-invoice-readiness.git ~/.agents/skills/e-invoice-readiness
```

Older Codex builds read `~/.codex/skills/e-invoice-readiness` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/e-invoice-readiness.git ~/.config/opencode/skills/e-invoice-readiness
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

Labelled sections: Readiness Summary; Readiness Scorecard (Dimension, Status, Gap, Next Step);
Master Data Gaps; Integration Needs; Questions for a Licensed Tax Agent; Disclaimer and
Verification; Escalation.

```
Not legal advice. This is an advisory readiness checklist, not tax or accounting advice.
It does not decide eligibility, thresholds, or effective dates, and does not certify readiness.
Prepared on 2026-12-06. Official pages change and may block automated checks; a human must verify the current requirement and effective date before acting.
Official source: https://www.hasil.gov.my
```

Worked example (fictional): Bina Jaya Trading Sdn Bhd, a building-materials distributor in Klang,
raises invoices in a basic accounting package and emails PDFs. The scorecard marks master data
as weak because customer tax identifiers are inconsistent, integration as missing, and validation
ownership as unclear. It gives next steps and questions for a licensed tax agent, with no
threshold, phase, or date.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 96.2) on 2026-12-06.

## Regional notes

Malaysia-first: the Inland Revenue Board (LHDN/HASiL) publishes e-Invoice guidance, at
https://www.hasil.gov.my. The skill does not quote a threshold, exemption, effective date,
rollout phase, or penalty; it states the obligation generally and requires verifying the current
requirement and effective date on the official page. Every output keeps the "Not legal advice"
block, source date, official URL, questions for a licensed tax agent, and an escalation
rule. It never declares a business ready, in scope, or exempt.

**Data-handling note:** do not accept customer or staff personal data in the prompt. Work from
categories and ranges, and redact names, tax identifiers, emails, phone numbers, and addresses
before sharing a document.

**Portability notes (SEA):** tax authorities and e-invoicing models differ by country. Keep the
readiness method; replace the official source and requirements.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
