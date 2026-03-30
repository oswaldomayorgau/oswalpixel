---
name: skill-architect
description: Meta-skill for creating and managing agent skills based on the standards from skills.sh and agentskills.io.
---

# Skill Creation Standard (skills.sh)

This document establishes the standard for creating and maintaining skills in this repository, following the guidelines from [skills.sh](https://skills.sh).

## 1. Directory Structure
All skills must be stored in the `.agents/skills/` directory:
- `.agents/skills/<skill-name>/SKILL.md` (Required: The core manifest and instructions)
- `.agents/skills/<skill-name>/scripts/` (Optional: Custom code or tools)
- `.agents/skills/<skill-name>/references/` (Optional: Documentation, papers, or logs)
- `.agents/skills/<skill-name>/assets/` (Optional: Templates, images, or data files)

## 2. SKILL.md Format
The `SKILL.md` file must include a YAML frontmatter followed by markdown instructions.

### YAML Frontmatter Template:
```yaml
name: kebab-case-name
description: A clear and concise description of the skill's purpose.
version: 1.0.0 (optional)
license: MIT (optional)
```

### Content Guidelines:
- **Procedural Knowledge**: Describe *how* to perform specific tasks, not just *what* they are.
- **Expertise-Driven**: Include specific patterns, common pitfalls, and "tricks of the trade" from real-world usage.
- **Constraints**: Define what the agent should *not* do or when the skill is *not* applicable.

## 3. Best Practices
- **Portability**: Ensure the skill does not depend on hardcoded paths outside its own directory.
- **Iterative Refinement**: Update the skill documentation based on real execution results.
- **Naming**: Use descriptive, kebab-case names (e.g., `github-workflow-manager`, `ui-design-standards`).

## 4. Workflows
When creating a new skill:
1. Identify a repeatable task or set of logic (e.g., "MQL5 compilation," "Premium UI design").
2. Create the folder in `.agents/skills/`.
3. Draft the `SKILL.md` focusing on specific instructions.
4. Add any supporting scripts or assets.
