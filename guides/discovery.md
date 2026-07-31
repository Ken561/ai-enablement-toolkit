# Discovery: getting oriented

**Fixes: acting before you understand the environment**

Intake only works if you can tell a real workflow from a demo, and if conversations with engineers do not require a translation step. This guide is about building that fluency fast, before you run anything.

## What to watch, day to day

You do not need permission to start observing. This begins on day one.

| Where to look | What you are actually watching for | Why it matters |
| --- | --- | --- |
| Issues | Not individual bugs. The pattern across issues, the same friction filed by different teams in different words | That pattern is intake material before anyone tells you about it directly |
| Pull requests | Whether AI assistance shows up in how a change was made, not whether the change is correct | Tells you if a tool is landing or just sitting there licensed and unused |
| READMEs and docs | Whether a team has already written down how they solved something | A well-documented repo is a pattern someone already packaged. Often the job is just to notice it and spread it |
| Shared context bundles | Whether shared context already exists, or every team starts from a blank page | Tells you whether packaging needs to be built or just found and pointed at |

## Two kinds of vocabulary

### Universal

Standard terms that mean the same thing everywhere. If these are unfamiliar, learn them first, because they come up constantly:

- **Repository (repo)** - a project's folder, with full version history and the conversations around it
- **Branch** - a separate copy of the project someone works on without disturbing the main version
- **Commit** - a single saved change with a note explaining what it does
- **Merge** - folding separate work back into the main version
- **Issue** - a tracked item of work: a bug, a request, a task
- **Pull request** - a proposed change awaiting review before it becomes official
- **Backlog** - tracked work not yet being worked on

### Local

This is the part that actually takes effort. Every organization has its own shorthand:

- What they call their AI initiative internally, which is often not what it is called externally
- Which repo or document is the real source of truth versus the official one
- Who the informal go-to person is for a given system
- Which acronyms are theirs alone

Ask for this directly rather than waiting to absorb it.

## Reading a workflow demo

When someone shows you an AI-assisted workflow, the question underneath is: how autonomous was this actually?

| What you observe | What it was | What it means |
| --- | --- | --- |
| They reviewed each suggestion line by line | Completions or chat | A useful convenience |
| They watched it edit across files and steered it | Agent mode | A supervised multi-step change |
| They handed off a task and it came back finished | Coding agent | A genuinely different way of working |

This distinction matters because a demo that looks impressive is not the same as a win worth packaging. You need to know which one you are looking at before deciding to build a pattern around it.

## Week one questions

The fastest way to close the local vocabulary gap is to ask for it:

- [ ] What do you call this initiative internally?
- [ ] Which repo or doc is the real source of truth?
- [ ] Who do people actually go to when something breaks?
- [ ] What has already been tried here, and what did you learn?
- [ ] Where do people currently complain when a tool does not work?

That last one usually identifies your first intake channel.

## Deliverable

Within two weeks: a short glossary of the organization's own terms and systems, and enough fluency that an intake conversation does not require translation in either direction.
