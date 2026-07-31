# Copilot governance controls

**Fixes: governance that exists as a slide rather than a configuration**

Governance is not a document you circulate. It is a set of switches someone actually configures. This is the practical list for GitHub Copilot in an enterprise setting, what each control does, and how to think about using it.

The framing that matters: every control here should exist so teams can move faster with confidence, not to add an approval queue. If a guardrail slows people down more than the risk it removes, that is a signal to change the guardrail.

## The controls

| Control | What it does | How to use it |
| --- | --- | --- |
| Policy management | Enables or disables Copilot features, agents, and models per organization and team | Turn on what a team is ready for. Stage advanced agents behind a sequencing plan rather than enabling everything at once |
| Content exclusions | Keeps specified repositories, directories, and files out of Copilot's context | Protect sensitive or regulated material from being used as context |
| Public code filter | Blocks suggestions that closely match publicly available code | Reduce IP risk. Note this works alongside GitHub's indemnity for Business and Enterprise plans |
| Audit logs | Record seat, policy, and exclusion changes | Give security and compliance a clear trail of who changed what |
| Data residency | Stores and processes data in a chosen region on Enterprise Cloud | Meet data localization requirements where they apply |

Official documentation:

- [Copilot policies for enterprises and organizations](https://docs.github.com/en/copilot/concepts/policies)
- [Configure content exclusion](https://docs.github.com/en/copilot/how-tos/configure-content-exclusion)
- [Reviewing audit logs for Copilot](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/review-audit-logs)

## What these controls do not cover

Being clear about the gaps is what makes the rest credible.

- **Audit logs do not capture prompts.** They record administrative changes, not what people typed.
- **Content exclusions only protect what was excluded before it was used.** Adding an exclusion later does not retroactively unwind anything.
- **No control substitutes for review.** Human review of AI output stays part of the process, not an afterthought.

## Sequencing

Roll capability out in order rather than all at once:

1. **Completions.** Lowest friction. Activates the seat.
2. **Chat.** The highest return for people who are not power users.
3. **Agents.** Only once the first two are habitual.

Handing someone an autonomous agent before they trust basic completions is a reliable way to produce a stalled seat and a bad story that travels faster than a good one.

## Getting security and legal involved

Bring them in during the seeding phase, not after a rollout stalls. The questions they will ask are predictable:

- What data leaves our environment, and where does it go
- What is our exposure if generated code resembles licensed code
- Who can turn features on and off, and is that logged
- How do we exclude sensitive material
- What is the review requirement for generated output

Every one of those has an answer in the table above. Having those answers ready in week one is worth more than any amount of persuasion later.
