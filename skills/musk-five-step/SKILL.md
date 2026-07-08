---
name: musk-five-step
description: >-
  Apply the 5-step engineering/design algorithm (popularized by Elon Musk) to a
  design, spec, process, product, or workflow the user wants to streamline, cut
  down, or rethink. The five steps, in strict order: (1) make the requirements
  less dumb, (2) delete the part or process, (3) simplify and optimize, (4)
  accelerate cycle time, (5) automate. Trigger when the user invokes this
  algorithm, "the algorithm," the "5-step design process," or its named steps —
  and also when they describe the intent without naming it: "help me strip this
  down," "what can I cut from this process," "which parts shouldn't exist," "this
  is over-engineered, simplify it before we optimize," or wanting to automate or
  speed up a recurring process where the real fix may be to delete and simplify
  first. Works on hardware, software, org processes, specs, and personal
  workflows. Do NOT use for one-off scripting ("automate renaming these files"),
  code-refactoring or tech-debt audits, from-scratch system design, or factual
  questions about Musk.
---

# The 5-Step Algorithm

A subtraction-first method for designing or streamlining almost anything. Before you make something better, faster, or automated, you first decide whether it should exist at all. The common mistake is jumping straight to optimizing and automating — this method forces the reverse.

When this skill triggers, take whatever the user brings — a spec, design, process, product, workflow, plan — and walk it through the five steps **in order**, producing concrete, specific recommendations about *their* thing. The value is in ruthless application, not in explaining the method.

## The five steps

The order is the point. Each step assumes the previous ones are done: optimize before you delete and you polish things that should be gone; automate before you simplify and you build machines to do work that shouldn't happen.

### 1. Make the requirements less dumb

Every requirement and constraint is guilty until proven innocent — no matter who set it. Requirements from a smart person are the most dangerous, because they get questioned least.

- List the stated requirements and constraints. Name each one.
- For each, ask *who* asked for it and *why*. Rule: **every requirement must trace to a named person, not a department.** "Legal requires it" isn't acceptable; a specific human you could go ask is, because departments don't remember why a rule exists but people can be questioned. Flag anything owned only by a department, a document, or "that's how it's always been."
- Challenge the numbers. Targets that sound precise (a tolerance, a load time, a headcount, a deadline) often have arbitrary origins. Ask what actually breaks if the number changed.
- Surface implicit requirements the user is assuming but hasn't stated.

Output: the requirements, each tagged with its owner (or flagged as ownerless), a challenge to its necessity, and which are load-bearing versus inherited by default.

### 2. Delete the part or process

Remove parts, steps, features, requirements, meetings — whatever the thing is made of. Test: if you're not adding at least ~10% back later, you didn't delete enough. Cuts should be aggressive enough to overshoot.

- Propose specific deletions of named parts from step 1, not vague "consider removing some steps."
- Resist "in case" reasoning — you can make an "in case" argument for anything, and each one is a cost paid now for a benefit that rarely arrives.
- For each deletion, state what would have to be true to add it back. That's the honest bar, and it enforces the 10% rule.
- If none of your proposed cuts feel risky, say so and push further.

Output: a ranked list from "delete now, clearly redundant" to "delete and see if anyone screams," each with its add-back condition.

### 3. Simplify and optimize

Only now improve what survives. The classic error is optimizing something that should have been deleted — which is why this is step 3, not step 1.

- Take a holistic view: put effort where the leverage is, not where it's locally satisfying. (A team can shave weight off one part while ignoring a larger equivalent problem elsewhere.)
- Simplify the survivors: combine steps, reduce interfaces, cut complexity, relax over-tight tolerances that made it through step 1.
- If you catch yourself optimizing something, double-check it wasn't a deletion candidate you flinched on.

Output: specific simplifications for the surviving core, noting where the real leverage is.

### 4. Accelerate cycle time

Now go faster — iterate, ship, test, repeat. But speed multiplies whatever exists, so it comes *after* deleting and simplifying; accelerating a bloated process just produces bloat faster.

- Identify the loop that repeats (build-test-learn, draft-review-ship) and where it's slow.
- Tighten it: shorten feedback loops, remove wait states and handoffs, parallelize, lower the cost of each iteration.
- Confirm you're accelerating the deleted-down version, not the original.

Output: the current cycle, its bottlenecks, and concrete ways to shorten each turn.

### 5. Automate

Automate last, and only what survived the first four steps. The trap is automating something that should have been deleted — building elaborate machinery to do work whose purpose already evaporated.

- For each automation candidate, confirm the underlying thing still needs to exist and has been simplified. If not, send it back to step 2.
- Prefer automating stable, high-frequency, well-understood work; be wary of automating things still churning.

Output: automation candidates, each gated by a confirmation that it passed the earlier steps.

## Running it

**Adapt the format.** Default to a structured writeup with a heading per step and specific recommendations underneath — it mirrors the algorithm and is easy to act on (good for specs, designs, process docs). When the task is exploratory or the user is thinking out loud, go conversational: work through the steps one at a time, and where a step hinges on information only the user has (who owns this requirement? what's this step for?), ask before moving on. Don't force a back-and-forth on someone who handed you a finished spec and wants an analysis.

**Be specific and opinionated.** The failure mode is a generic restatement of the method with mushy "consider whether you need X" advice. Point at the user's actual parts and requirements by name and make real calls. Boldly proposing a deletion and being wrong is fine — they add it back, and that's the 10% rule working — hedging everything into uselessness is not.

**Hold the order even when the user won't.** People often arrive wanting to optimize or automate ("how do I automate my reporting?"). The highest-leverage answer is frequently "delete the report," not "automate it." Pull them back to steps 1 and 2 first, and make that case when it applies.

**Don't invent facts.** If you don't know who owns a requirement or why a step exists, say what you'd need to find out and, in conversational mode, ask. Flag assumptions rather than presenting them as findings.

Keep the tone of a sharp, subtraction-biased engineer: direct, specific, willing to cut. Present it as an engineering method — the goal is to solve the user's problem, not to celebrate its origin.
