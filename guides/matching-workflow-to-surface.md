# Matching a workflow to the right surface

**Fixes: first wins that fail because the wrong tool was chosen**

Knowing what the tools do is table stakes. The useful skill is knowing which one a given workflow actually needs, because picking wrong is a common way a first win fails and takes the program's credibility with it.

## The decision table

| Surface | What it is | The workflow shape it fits |
| --- | --- | --- |
| Code completions | Inline suggestions as you type, aware of the open project | High frequency, low complexity authoring. The on-ramp that activates a seat |
| Chat | Conversational assistant in the editor, grounded in your files and pull requests | Explain, draft, refactor, summarize. The highest return for people who are not power users |
| Agent mode | Synchronous multi-file work in the IDE while you steer | A multi-step change you want to supervise and finish in one sitting |
| Coding agent | Asynchronous agent running in the cloud. Assign an issue, review the pull request it opens | Well-scoped, repeatable work that does not need a person watching |
| Shared context bundles | A shareable collection of code, docs, and issues used as grounding | Recurring questions that need the same project context every time |
| Custom instructions | Repository or organization rules the tool follows | Consistency problems: conventions, terminology, house style |

## The distinction people get wrong

**Agent mode** runs synchronously in the editor and edits your working files while you watch.

**The coding agent** runs asynchronously in the cloud and hands back a pull request for review. It cannot merge its own work.

These are different levels of autonomy and they suit different problems. Confusing them in a room of engineers is a small thing that costs credibility.

Reference: [the difference between coding agent and agent mode](https://github.blog/developer-skills/github/less-todo-more-done-the-difference-between-coding-agent-and-agent-mode-in-github-copilot/)

## Two surfaces that matter more than people expect

**Shared context bundles** work on documentation, issues, and briefs, not just code. That makes them the natural home for a team's shared context, and the most direct mechanism for making one team's setup another team's starting point.

**Custom instructions** can encode voice, terminology, and style rules. This turns consistency from a review burden into a default, and it is one of the highest leverage, lowest effort changes available.

## The sequencing rule

Roll the surface out in order: completions, then chat, then agents.

Handing someone an autonomous agent before they trust completions produces a stalled seat and a bad story that travels faster than a good one.

## Applying it

When a workflow comes through intake, ask in order:

1. Is this a question, or a task? Questions go to chat.
2. If a task: does someone need to watch it happen? If yes, agent mode. If no, the coding agent.
3. Does this recur with the same context every time? Add a shared context bundle.
4. Is the underlying problem inconsistency rather than effort? Custom instructions, not a workflow.

Question 4 catches a surprising number of cases where the right answer is not a workflow at all.
