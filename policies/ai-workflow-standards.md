# AI workflow standards

**Fixes: standards that land as blockers**

## The problem

Standards usually get introduced the same wrong way: all at once, as a hard rule, on a Tuesday. Someone tries to ship work, hits a wall they have never seen before, and their first experience of the new standard is that it broke their day.

That does two kinds of damage. The obvious one is the blocked work. The worse one is that the program that introduced the rule now reads as an obstacle. Once people file you under "the person who slows things down," everything you propose afterward starts in a hole.

There is also a quieter failure. A rule with no exception path is not a standard, it is a bottleneck, and bottlenecks get routed around. That is worse than not having the rule, because now the risk is invisible instead of managed.

## The pattern: seed, evaluate, enforce

This sequence is adapted from how GitHub's OSPO rolled out open source license compliance. They seeded a policy from licenses they already accepted, ran it in Evaluate mode where it annotated pull requests without blocking merges, left it there for about a month, and only then moved to Active enforcement with an exception path.

### 1. Seed: start from what is already true

Write the first version of the standard from what your strongest teams already do, not from an ideal.

If three teams have independently converged on a similar practice, that convergence is your draft. It is already proven in your environment, and those teams become advocates rather than targets.

**Do not** write the standard from a best-practices article, a vendor deck, or what you wish people did.

### 2. Evaluate: recommend, do not block

Publish it visibly, but with no enforcement. Depending on what the standard covers, that might look like:

- A checklist in the pull request template
- A section in the team handbook or wiki
- A recurring mention at office hours
- An automated check running in a non-blocking mode, where such a check exists

Leave it there for about a month. Nothing is blocked. Nobody is penalized.

### 3. Enforce: only where it matters

At the end of the evaluation window, decide what actually earned enforcement. Most guidance should stay a recommendation permanently. Only a few things justify becoming a requirement.

When you do enforce, ship the escape hatches at the same time:

- A named `<EXCEPTION_OWNER>` who can approve exceptions
- A documented path for requesting one
- A way to temporarily relax the requirement when something urgent has to ship

## Why the evaluation window is not a delay

It does two jobs at once.

**It teaches the organization.** People meet the standard in the real context where it applies, at zero cost to being wrong. By enforcement day it is old news rather than an ambush.

**It teaches you.** You find out which requirement is load-bearing, which one you invented and nobody needed, and which problem is better solved with tooling than with a rule.

That second job is the one people underestimate. A typical outcome is that you start with three requirements and ship one, having discovered that a second was unnecessary and a third was better fixed by removing friction rather than adding a rule.

## Worked example

An organization notices that AI-drafted documentation is shipping faster but quality is drifting: stale product names, unverified figures, inconsistent voice.

**Seed.** Two teams already handle this well. They verify figures, check product names against live docs, and read once for voice. That becomes the draft standard.

**Evaluate.** It goes into the pull request template as a checklist. It appears as a reminder, blocks nothing, runs for a month.

**What the month revealed:**

| What was assumed | What the month showed | What was done |
| --- | --- | --- |
| Verifying figures matters | Caught real errors, more than expected | Made it the one required check |
| Voice review matters | Nearly everyone skipped it, nobody complained about voice | Left it a recommendation |
| Product names were carelessness | People genuinely did not know which names were current | Built a shared context bundle with current terminology, so the problem stopped instead of getting policed |

**Enforce.** One required check, with a named person who can wave something through when a launch is time-sensitive.

The standard got smaller after evaluation, and it is followed because it is short, obviously justified, and nobody was ambushed by it.

## A limitation worth naming

License compliance has an automated technical check behind it. Most AI workflow standards do not. So Evaluate mode for AI enablement is usually a social and process practice rather than a switch you flip.

Borrow the sequence and the reasoning. Do not assume the tooling exists.

## Policy template

Copy and adapt:

---

### `<COMPANY_NAME>` AI workflow standard: XXX

**Status:** seeded / evaluating / enforced
**Owner:** `<ENABLEMENT_CONTACT>`
**Evaluation period:** XXX to XXX
**Exception owner:** `<EXCEPTION_OWNER>`

**What this covers**

XXX

**Where this came from**

This standard was drafted from practices already in use by XXX. It was not written from scratch.

**During evaluation**

This is a recommendation. Nothing is blocked. If you find it impractical, say so in `<INTAKE_CHANNEL>`, because that feedback is the point of this period.

**After evaluation**

Only the requirements that proved necessary will become binding. The rest stay as guidance.

**Requesting an exception**

Contact `<EXCEPTION_OWNER>`. Exceptions are expected and are not a failure of the standard.
