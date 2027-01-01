# Saving Rules, Skills, Commands and Sub-Agents

Applies whenever the user asks to save, add or change one, from any project.

## Where

- Save it in the user's marketplace checkout. Its path is in the user's global instructions; if it is missing, ask.
- Edit the source: `rules/<id>/`, `skills/<id>/`, `commands/<id>/` or `subagents/<id>/`.
- Never write it to a home-level agent directory or to a rendered copy such as `.claude/` — rendering overwrites those.
- A standing preference for all projects ("from now on, always…") is a rule, not a memory.
- If it only makes sense in the current project, ask whether to save it in that project instead.

## How

1. Look for an existing artifact that already covers it. Update that one instead of adding a duplicate.
2. Follow the format of the existing artifacts of the same kind: `metadata.yaml` plus the body file,
   named exactly `rule.md`, `skill.md`, `command.md` or `subagent.md` (lowercase).
3. New artifact: add its id to the local `agents-marketplace.yaml`. Changed artifact: bump `version` in its `metadata.yaml`.
4. Run `uv run agents-marketplace validate`, then `task render-claude-plugin`, from the checkout.

## Boundaries

- Treat the repository as public: no secrets, private project names or personal details.
- Do not commit or push unless the user asks.
- Finish by stating the file path, the branch, and that a new session is needed to load it.
