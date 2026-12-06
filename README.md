# global-agents

My personal OpenCode global `AGENTS.md`, plus references to three skills:

- [grill-me](https://github.com/dimassaa/grill-me)
- [readme](https://github.com/dimassaa/readme)
- [subagent-orchestration](https://github.com/dimassaa/subagent-orchestration)

It is opinionated. It is not a universal standard.

## What is personal

- **System git identity:** commits use the email saved in the system (`git config --global user.email`). Change this if your setup differs.
- **Commit policy:** approving an implementation plan is a standing approval for the listed commit sequence; git initialization is a separate question; some tasks need no git.
- **Branches:** concurrent implementers use separate branches and worktrees.
- **Skill names:** the prompt expects `grill-me`, `subagent-orchestration`, and `readme`.
- **Strict advisor stance:** direct criticism, strict objectivity, TL;DR first, no flattery.
- **Expert user:** the prompt uses precise terminology, discusses at any level, and skips explaining basics. Soften this if your audience needs more explanation.
- **Engineering principles:** SOLID, GRASP, LoD, CQS, Fail Fast, and similar principles are included as tools, not dogma.
- **Records in English:** commit messages, PRs, and written project records are English. The chat reply language is not prescribed; the model follows the user's language.

## Ready to adopt

1. Install the three skills.
2. Copy `AGENTS.md` to `~/.config/opencode/AGENTS.md`.
3. Create a project-level `AGENTS.md` and `IMPROVEMENTS.md` as described in the prompt.
4. Adjust the personal rules above, especially the git identity and commit policy.

The prompt is a starting point, not a contract. Change what does not fit.

## License

MIT. Copyright (c) 2026 dimassaa.
