# musk-five-step

A [Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that applies the 5-step engineering/design algorithm — popularized by Elon Musk — to anything you want to streamline, cut down, or rethink: a spec, a design, a product, an org process, or a personal workflow.

## Background

Musk laid out the five-step process in his 2021 [Starbase factory tour interview](https://www.youtube.com/watch?v=t705r8ICkRw) with Tim Dodd (Everyday Astronaut), describing it as a checklist he arrived at after making the same mistakes repeatedly at Tesla and SpaceX — most famously the over-automated Model 3 production line, where enormous effort went into building machines to speed up steps that, on inspection, shouldn't have existed at all. One battery-pack assembly step glued fiberglass mats between the pack and the floor pan; robots kept fumbling it and slowing the line. When someone finally asked *why* the mats were there, the noise-reduction team thought they were for fire safety and the fire-safety team thought they were for noise. Nobody needed them. The part was deleted, and with it the entire automation problem.

That's the failure mode the algorithm exists to prevent, and it's why the steps are ordered the way they are. In Musk's words: *"Possibly the most common error of a smart engineer is to optimize a thing that should not exist."* Everyone's instinct — individuals and organizations alike — is to jump straight to steps 3–5, because optimizing and automating feel like progress. Questioning requirements and deleting parts feel like going backwards. The algorithm forces the uncomfortable subtraction work first.

## The algorithm

The five steps, in strict order. The order is the point — each step assumes the previous ones are done:

1. **Make the requirements less dumb.** Every requirement must trace to a named person, not a department. Challenge the numbers.
2. **Delete the part or process.** If you're not adding ~10% back later, you didn't delete enough.
3. **Simplify and optimize.** Only now — the classic error is optimizing something that should have been deleted.
4. **Accelerate cycle time.** Speed multiplies whatever exists, so go fast only after deleting and simplifying.
5. **Automate.** Last, and only for what survived the first four steps.

Instead of explaining the method, the skill *runs* it: it walks your actual spec/process/design through all five steps and produces specific, opinionated recommendations — named deletions with add-back conditions, ownerless requirements flagged, bottlenecks in your iteration loop, and automation candidates gated by the earlier steps.

## Example prompts

- "Run the 5-step algorithm on this product spec."
- "This deployment process feels over-engineered — what can we cut?"
- "Which parts of this onboarding flow shouldn't exist?"
- "How do I automate my weekly reporting?" *(the skill will first ask whether the report should exist at all)*

## Why a skill instead of a prompt?

You could paste the method into a prompt, but a skill makes it durable. [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) are folders of instructions that Claude loads on demand: install once, and Claude recognizes when the algorithm applies — even when you don't name it — and holds the discipline the method depends on. That matters here more than for most methods, because the natural pull (yours and Claude's) is toward step 5: when someone asks "how do I automate X," the easy answer is an automation plan. The skill's job is to pull the conversation back to steps 1 and 2 first, ask who owns each requirement, propose deletions aggressive enough to overshoot, and only then optimize, accelerate, and automate what survives.

## Installation

### Claude Code — as a personal skill

Copy the skill folder into your personal skills directory:

**macOS / Linux:**

```bash
git clone https://github.com/leozheng265/musk-five-step.git
mkdir -p ~/.claude/skills
cp -r musk-five-step/skills/musk-five-step ~/.claude/skills/
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/leozheng265/musk-five-step.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse musk-five-step\skills\musk-five-step "$env:USERPROFILE\.claude\skills\"
```

To install for a single project instead, copy it to `.claude/skills/` inside that project.

### Claude Code — as a plugin

This repo doubles as a plugin marketplace. In Claude Code:

```
/plugin marketplace add leozheng265/musk-five-step
/plugin install musk-five-step@musk-five-step
```

### Claude.ai (web/desktop)

1. Zip the inner skill folder so `SKILL.md` is at the top level of a `musk-five-step/` directory inside the zip:
   ```bash
   cd skills && zip -r musk-five-step.zip musk-five-step
   ```
2. In claude.ai, go to **Settings → Capabilities → Skills** and upload the zip.

### Claude API / Agent SDK

Skills folders work anywhere [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) are supported — point your agent's skills directory at `skills/musk-five-step/`.

## Usage

Once installed, the skill triggers automatically when you invoke "the algorithm" / "the 5-step design process" by name, or when you describe the intent — stripping something down, cutting a process, simplifying before optimizing, or automating a recurring workflow (where the real fix may be deletion).

It deliberately does **not** trigger for one-off scripting tasks, code-refactoring/tech-debt audits, from-scratch system design, or factual questions about Musk.

## Repo structure

```
.
├── .claude-plugin/
│   ├── plugin.json          # Claude Code plugin metadata
│   └── marketplace.json     # Lets this repo act as its own marketplace
├── skills/
│   └── musk-five-step/
│       └── SKILL.md         # The skill itself
├── LICENSE
└── README.md
```

## License

[MIT](LICENSE)
