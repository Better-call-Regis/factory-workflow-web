# Web workflow

A [Local Software Factory](https://github.com/Better-call-Regis/ai-software-factory) workflow for web development. You approve an HTML mockup before any code is written; the code then goes through a code review, an SEO review and a UX/UI review, and ends in a pull request.

```
┌───────────────────────────────────────┐◄─────┐
│ spec          agent spec              │      │
└───────────────────┬───────────────────┘      │
                    ▼                          │
┌───────────────────────────────────────┐◄──┐  │
│ mockup        agent mockup            │   │  │
└───────────────────┬───────────────────┘   │  │
                    ▼                       │  │
┌───────────────────────────────────────┐   │  │
│ ux-review     reviews ux-reviews.yaml ├───┤  │  on fail → mockup
└───────────────────┬───────────────────┘   │  │
                    ▼                       │  │
┌───────────────────────────────────────┐   │  │
│ human-review  human feedback          ├───┴──┘  goto → mockup, spec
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
3. **ux-review**: reviews the mockup, and sends it back until nothing would hurt a user.
4. **human-review**: you look at the spec and the mockup, then approve or send the task back to either.
5. **plan** and **build**: the plan and the code follow the approved mockup, tests first.
6. **review**: `/code-review`, SEO, and UX/UI against the mockup.
7. **pr**: one PR per changed repo.

## Requirements

- Claude Code: the workflow's agents and reviews run with it.
- Node.js and the GitHub CLI.
- Two public skills, pinned in `skills-lock.json`. factory installs them in the workflow's own folder:

| Skill | Used by | Source |
| --- | --- | --- |
| `web-design-guidelines` | `ux-review`, `ux-ui-review` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| `seo-audit` | `seo-review` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |

factory 0.1.19 and earlier do not install them: run `npx skills add <source> --skill <name> --global --agent claude-code` for each.
