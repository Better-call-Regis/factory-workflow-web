# Web workflow

A [Local Software Factory](https://github.com/Better-call-Regis/ai-software-factory) workflow for web development. You approve an HTML mockup, a UX review then checks it, and only after that is any code written; the code goes through a code review, an SEO review and a UX/UI review, and ends in a pull request.

```
┌───────────────────────────────────────┐◄──┐
│ spec          agent spec              │   │
└───────────────────┬───────────────────┘   │
                    ▼                       │
┌───────────────────────────────────────┐◄──┼──┐
│ mockup        agent mockup            │   │  │
└───────────────────┬───────────────────┘   │  │
                    ▼                       │  │
┌───────────────────────────────────────┐   │  │
│ human-review  human feedback          ├───┴──┤  goto → mockup, spec
└───────────────────┬───────────────────┘      │
                    ▼                          │
┌───────────────────────────────────────┐      │
│ ux-review     reviews ux-reviews.yaml ├──────┘  on fail → mockup
└───────────────────┬───────────────────┘
                    ▼
┌───────────────────────────────────────┐
│ plan          agent planner           │
└───────────────────┬───────────────────┘
                    ▼
┌───────────────────────────────────────┐◄──┐
│ build         agent builder           │   │
└───────────────────┬───────────────────┘   │
                    ▼                       │
┌───────────────────────────────────────┐   │
│ review        reviews reviews.yaml    ├───┘     on fail → build
└───────────────────┬───────────────────┘
                    ▼
┌───────────────────────────────────────┐
│ pr            agent pr                │
└───────────────────┬───────────────────┘
                    ▼
                   done
```

1. **spec**: the spec of your request, in your project's format.
2. **mockup**: static HTML pages next to the spec, to open in a browser.
3. **human-review**: you look at the spec and the mockup, then approve or send the task back to either. No review ran yet: the mockup may still have mobile or accessibility flaws.
4. **ux-review**: reviews the mockup you approved. If something would hurt a user, the mockup is fixed and comes back to you for approval.
5. **plan** and **build**: the plan and the code follow the approved and reviewed mockup, tests first.
6. **review**: code (`/code-review` with Claude Code, the same kind of review in plain instructions with another agent), SEO, and UX/UI against the mockup.
7. **pr**: one PR per changed repo.

## Requirements

- A coding agent factory can run: Claude Code, Codex or OpenCode (see [Coding agent](#coding-agent)).
- factory 0.1.18 or later.
- Node.js and the GitHub CLI.
- Two public skills, pinned in `skills-lock.json`. factory installs them in the workflow's own folder:

| Skill | Used by | Source |
| --- | --- | --- |
| `web-design-guidelines` | `ux-review`, `ux-ui-review` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| `seo-audit` | `seo-review` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |

factory 0.1.19 and earlier do not install them: run `npx skills add <source> --skill <name> --global --agent <agent>` for each, with `claude-code`, `codex` or `opencode` as the agent.

## Coding agent

The workflow's own agents and reviews name no coding agent and no model: they run with yours. Choose it in the `run` section of your project's factory config:

```yaml
run:
  coding_agent: codex # or opencode, claude-code
```

This also applies to `spec` and `pr`, which come from factory's default workflow. Without it, factory uses Claude Code. Add `model:` to choose one, or `agents:` to choose per agent or review.

The `/factory` session that drives the process still runs in Claude Code.
