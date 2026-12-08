# Agent Skills

A collection of reusable, model-agnostic skills for AI-assisted software engineering.

The objective is to establish consistent, repeatable engineering workflows without introducing unnecessary process or coupling them to a particular model or agent.

Skills are developed and refined incrementally based on practical usage.

## Available Skills

| Skill | Description |
|---|---|
| [code-review](./code-review/SKILL.md) | Review code for correctness, robustness and maintainability. |

## Installation

Clone the repository:

```bash
git clone https://github.com/luke-lorenzini/agent-skills.git
cd agent-skills
```

Create symbolic links to individual skill directories in your agent's global skills directory.

| Agent | Global skills directory |
|---|---|
| Codex | `~/.agents/skills/` |
| Zed | `~/.agents/skills/` |
| Claude Code | `~/.claude/skills/` |
| Antigravity | `~/.gemini/config/skills/` |

For example, to install `code-review` for Codex or Zed:

```bash
mkdir -p ~/.agents/skills
ln -s "$(pwd)/code-review" ~/.agents/skills/code-review
```

Symbolic links allow existing skills to be updated directly from the repository without reinstalling them.

## Usage

Invoke a skill using your agent's supported invocation mechanism and provide the relevant context.

For example, in Zed or Claude Code:

```text
/code-review Review my unstaged changes.
```

## Structure

Each skill resides in its own directory and contains a `SKILL.md` file conforming to the [Agent Skills specification](https://agentskills.io/specification).

```text
agent-skills/
├── README.md
└── code-review/
    └── SKILL.md
```

## Principles

- Keep skills concise and composable.
- Remain model and vendor agnostic where possible.
- Introduce complexity only when justified by practical experience.
- Prefer evidence over speculation.
- Preserve human ownership of engineering decisions.
- Continuously refine skills based on observed results.
