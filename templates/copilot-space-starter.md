# Shared context bundle: starter template

A shared context bundle collects the code, documentation, issues, and instructions that a tool should use as grounding when answering questions about a project. In GitHub Copilot this is a Space.

The value is that it turns a team's working context into something another team can point at and immediately get useful answers from, rather than starting from a blank page.

## What belongs in one

| Include | Why |
| --- | --- |
| The primary repo or repos | The actual source of truth for how things work |
| Key documentation | Setup guides, architecture notes, runbooks |
| Relevant open issues | Current state, known problems, in-flight work |
| Custom instructions | Conventions, terminology, house style |
| A short orientation note | What this project is and who it is for |

## What to leave out

- Anything sensitive or regulated. Check content exclusion policy first.
- Stale documentation. Wrong context is worse than no context.
- Everything the team has ever produced. A bundle that includes too much answers less precisely.

## Starter structure by bundle type

### Program or project bundle

**Purpose:** answering "how does this program work and where does it stand"

- Program documentation and charter
- Current roadmap or plan
- Open issues in the tracking repo
- Glossary of program-specific terms
- Orientation note: what this program is, who owns what, where decisions are recorded

### Documentation bundle

**Purpose:** drafting and maintaining content consistently

- The docs repo
- Style guide and voice guidance
- Current product naming and terminology
- Recent examples of good output
- Orientation note: who the audience is, what tone to use, what to never do

### Onboarding bundle

**Purpose:** helping someone new get productive

- Setup and environment documentation
- Architecture overview
- Common first tasks
- Who to ask about what
- Orientation note: what a new person should read first and in what order

## Orientation note template

Every bundle should open with something like this:

---

**What this is:** XXX

**Who it is for:** XXX

**What you can ask it:** XXX

**What it will not know:** XXX

**Maintained by:** `<ENABLEMENT_CONTACT>`

**Last reviewed:** XXX

---

That last field matters more than it looks. A bundle nobody has reviewed in six months quietly becomes a source of wrong answers.

## Maintenance

Bundles decay. Build a review into the rhythm:

- Review quarterly, or after any significant product or process change
- Remove stale documents rather than adding a correction alongside them
- When a recurring question is not answered well, that is a signal to add context, not to answer it manually again
