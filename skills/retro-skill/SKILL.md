---
name: retro-skill
description: Capture a successfully completed workflow as a repeatable Agent Skill. Use after an agent has finished a task and the user wants to turn the discovered workflow, commands, checks, decision points, or project-specific process into a useful SKILL.md for future agents.
argument-hint: "What workflow did we just complete?"
---

# Retro Skill

Create a skill from the workflow that just succeeded. The goal is not to document everything that happened; it is to preserve the smallest set of instructions that would help a future agent repeat the useful parts reliably.

## Workflow

1. Reconstruct the successful path from the conversation, diffs, commands, files, errors, and final verification.
2. Identify what was reusable: triggers, prerequisites, decision points, commands, file locations, validation checks, gotchas, and expected outputs.
3. Remove one-off details: temporary filenames, accidental detours, failed guesses, machine-specific state, secrets, timestamps, and task-specific prose.
4. Decide whether this should be a new skill or an update to an existing skill. Prefer updating an existing skill when the workflow is a variant of the same job.
5. Draft `SKILL.md` with clear frontmatter and concise instructions.
6. Verify the skill against the completed task: a future agent following only the skill plus normal repo context should know what to do first, how to proceed, and how to check success.

## What To Capture

Include only durable knowledge:

- When the skill should be used, written into the `description`.
- The shortest reliable sequence of steps.
- Commands or tools that were necessary, including working directories when important.
- Required files, APIs, conventions, or local rules the agent must inspect.
- Branching logic for common cases.
- Validation steps and what success or failure looks like.
- Safety constraints, especially for destructive operations, credentials, user data, or git history.

Do not include:

- A transcript summary.
- Praise, rationale, or narrative about the previous agent.
- Debugging dead ends unless they reveal a real pitfall.
- Details tied only to the specific completed task.
- Generic advice the base agent already knows.

## Skill Structure

Use this shape unless the workflow clearly needs something else:

```markdown
---
name: concise-skill-name
description: Specific third-person description of what the skill does and when to use it.
argument-hint: "Optional hint when user arguments are useful"
disable-model-invocation: true
---

# Human Readable Title

One short paragraph describing the outcome the skill produces.

## Workflow

1. First durable step.
2. Second durable step.
3. Verification step.

## Checks

- Check one.
- Check two.

## Pitfalls

- Known durable pitfall and how to avoid it.
```

Omit `disable-model-invocation: true` only when the skill should be auto-discovered from ordinary user requests. Keep the main `SKILL.md` under 500 lines. Add supporting files only when examples or references would otherwise crowd the main skill.

## Retrospective Questions

Answer these before writing:

- What made the completed workflow non-obvious?
- What did the agent have to inspect before acting?
- Which step, if skipped, would most likely cause a future failure?
- What validation gave confidence that the workflow was complete?
- What should a future agent avoid repeating from this run?

## Quality Bar

The finished skill is useful when it lets a future agent act without re-learning the same workflow, but still leaves room for judgment. Prefer direct imperatives, concrete checks, and local conventions over broad principles.
