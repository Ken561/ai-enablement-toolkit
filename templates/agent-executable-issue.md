# Writing an agent-executable issue

Most people write issues for humans. Humans fill gaps, ask clarifying questions, and infer intent. An asynchronous agent does none of that: it works from what is written.

Scoping an issue an agent can actually finish is a distinct skill, and it is often the difference between the agent working well and disappointing everyone.

## What makes an issue agent-ready

**Bounded.** The change is contained enough that success is obvious. If you cannot describe what "done" looks like in a sentence, it is not ready.

**Verifiable.** There is a way to check the result. Tests pass, links resolve, output matches a stated format.

**Self-contained.** All the context needed is in the issue or in the repo. Nothing depends on a conversation the agent was not part of.

**Non-architectural.** Agents execute well-scoped tasks. They do not make good design decisions about system structure. Keep those with humans.

## Template

Copy and fill:

---

### Title

A specific action, not a topic. "Fix broken links in the setup guide" rather than "Documentation issues."

### What needs to change

Describe the current state and the desired state. Be explicit about scope: which files or areas are in scope, and which are explicitly not.

### Why

One or two sentences. This helps the agent make sensible judgment calls in edge cases.

### Acceptance criteria

- [ ] Specific, checkable condition
- [ ] Specific, checkable condition
- [ ] Existing tests still pass

### Out of scope

List anything nearby that should not be touched. This is the most commonly omitted section and the most useful one.

### Context

Link relevant files, prior issues, or documentation. Point at the source of truth rather than restating it.

---

## Common failure modes

| What went wrong | The cause | The fix |
| --- | --- | --- |
| Agent changed more than expected | No "out of scope" section | Always state boundaries explicitly |
| Result was technically correct but wrong | The "why" was missing | One sentence of intent prevents most of this |
| Agent could not complete it | Task was architectural, not executional | Split the decision from the execution. Humans decide, agents execute |
| Output needed full rewrite | Acceptance criteria were vague | Make every criterion checkable |

## A useful practice

Before assigning to an agent, ask: could a competent contractor who has never seen this codebase complete this from the issue alone?

If no, the issue is not ready. That question catches most problems before they cost a cycle.
