# ai-enablement-toolkit

Helping teams roll out AI development tools without the rollout stalling.

The purpose of this repo is to help program managers, enablement leads, and open source program offices run AI tool adoption as a repeatable program rather than a one-time launch. It shares the policies, guides, and templates that cover roughly the first 90 days of an organization's AI enablement effort.

This is meant as a companion to existing resources like [github/github-ospo](https://github.com/github/github-ospo), the [TODO Group](https://todogroup.org/) guides, and [opensource.guide](https://opensource.guide). Those cover open source program operations. This repo focuses on a narrower problem: you have licenses, you have some enthusiasm, and you need a system that turns scattered individual wins into patterns other teams can start from.

## The problem this addresses

Most AI tool rollouts do not fail because the tools are bad. They stall in five specific ways:

| Failure | What it looks like |
| --- | --- |
| Unrouted | Requests arrive through surveys, chat, office hours, and hallway conversations with no single front door |
| Unprioritized | More candidate workflows than there is capacity to build them |
| Non-transferable | One team's win stays with that team because nobody packaged it |
| Unmeasured | No shared definition of adoption, so leaders cannot see whether it is landing |
| Rhythm-less | Without a recurring cadence, momentum decays back into individual heroics |

Everything in this repo maps to one of those five.

## Adopting and adapting

Feel free to use, modify, and adopt these policies, guides, and templates. They are open source.

If you are adopting them, run a quick search for the following placeholder values and replace them with your own:

- `<COMPANY_NAME>`
- `<TEAM_NAME>`
- `<ENABLEMENT_CONTACT>`
- `<INTAKE_CHANNEL>`
- `<EXCEPTION_OWNER>`
- `XXX`

These are used wherever a policy points at an internal team, a specific channel, or a named owner.

## Directory

### Policies

- [AI workflow standards](policies/ai-workflow-standards.md) - how to introduce a standard without it landing as a blocker
- [Copilot governance controls](policies/copilot-governance-controls.md) - the switches worth configuring, and what they do not cover
- [AI output review](policies/ai-output-review.md) - review discipline that scales with generation speed

### Guides

- [Discovery: getting oriented](guides/discovery.md) - how to read a technical org before you change anything
- [Intake and prioritization](guides/intake-and-prioritization.md) - one front door, and how to rank what comes through it
- [Matching a workflow to the right surface](guides/matching-workflow-to-surface.md) - which AI capability fits which shape of work
- [Enablement sessions](guides/enablement-sessions.md) - the formats that actually move adoption
- [Measuring adoption](guides/measuring-adoption.md) - a KPI ladder where every stage has an action attached
- [Packaging wins](guides/packaging-wins.md) - turning one team's result into another team's starting point
- [The first 90 days](guides/first-90-days.md) - a phased rollout where each month earns the next

### Templates

- [Intake rubric](templates/intake-rubric.md) - scoring sheet for candidate workflows
- [Agent-executable issue](templates/agent-executable-issue.md) - how to scope an issue an agent can actually finish
- [Copilot Space starter](templates/copilot-space-starter.md) - what belongs in a shared context bundle
- [Session formats](templates/session-formats.md) - five enablement formats and when to use each
- [Leader update](templates/leader-update.md) - a monthly update that is a decision aid, not a data dump

## About this toolkit

These patterns come from running AI enablement programs at enterprise scale, including GitHub Copilot and Claude Code adoption across a large financial services technology organization spanning multiple engineering towers and business units.

The specific artifacts from that work are internal and stay internal. What is published here is the reusable shape: the intake rubric, the rollout sequence, the measurement ladder, and the templates, rewritten generically so any organization can fork them and fill in their own context.

Some of the sequencing here, particularly the evaluate-before-enforce pattern in the standards policy, is adapted from how GitHub's own OSPO rolled out license compliance. That approach is documented in [their blog post on maintaining compliance for open source dependencies](https://github.blog/enterprise-software/governance-and-compliance/how-github-maintains-compliance-for-open-source-dependencies/).

## Contributions

Contributions are welcome. Open an issue, or fork the repo, make your changes, and open a pull request. If you have adapted any of this for your own organization and learned something, that is the most useful kind of contribution.

## License

Code in this repo is licensed under MIT. Documentation is licensed under CC BY-SA 4.0.
