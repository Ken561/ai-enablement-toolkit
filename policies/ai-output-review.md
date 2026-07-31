# AI output review

**Fixes: generation speed outpacing review discipline**

## The problem

AI tools make generating output faster. They do not make reviewing it faster. If review discipline does not scale alongside generation, the result is rework, and eventually a quality incident that sets the whole program back.

This is the single most common way an AI rollout produces a bad quarter after a good one.

## The principle

Teach the review habit alongside the tool, in the same session, not as a follow-up.

An enablement session that shows someone how to generate something without also showing them how to check it has taught half a workflow.

## Review expectations by risk level

Adapt these tiers for `<COMPANY_NAME>`:

| Risk level | Examples | Review requirement |
| --- | --- | --- |
| Low | Internal drafts, exploratory code, personal notes | Author review only |
| Medium | Documentation, release notes, internal tooling | Author review plus one reviewer |
| High | Anything customer-facing, anything with figures or claims, security-relevant code | Author review plus reviewer, with factual claims verified against a source |
| Highest | Regulated content, public statements, anything with legal exposure | Existing approval process applies unchanged. AI assistance does not shorten it |

## The specific failure modes to teach

People review AI output badly in predictable ways. Name these directly in training:

**Fluency bias.** Well-written output reads as correct. It is not the same thing. The more confident the prose, the more carefully the facts need checking.

**Plausible specifics.** Invented figures, dates, names, and citations are the highest-risk category because they look exactly like real ones. Any number that appears in AI-assisted output should be traceable to a source.

**Scope drift.** Agents that work across multiple files can change more than intended. Review the whole diff, not just the part you asked about.

**Stale context.** The model may be working from an outdated understanding of your product, naming, or structure. Shared context bundles reduce this but do not eliminate it.

## What to require versus recommend

Following the [AI workflow standards](ai-workflow-standards.md) pattern, most of this should start as recommendation.

The one thing worth enforcing early: **any factual claim or figure in published output must be verified against a source before it ships.** That single requirement catches the highest-consequence failure mode and is easy to justify.

Everything else earns its way into enforcement, or does not.
