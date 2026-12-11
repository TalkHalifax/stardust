# The Stardust team

Updated December 11, 2026.

Matt owns Stardust. His orchestrator runs the team; every agent reports to her. Each agent's powers are set by its
policy in `.claude/agents/policy/`, enforced by the agent guard (the same guard, rules and tests as TalkHalifax).

| Agent | Name | Level | Owns | Can't |
| --- | --- | --- | --- | --- |
| orchestrator (Matt's main session) | Maeve Sinclair | L5 | Jobs, briefs, checks, commits, pull requests, docs | Merge, push to `main`, handle secrets |
| `device-builder` | Declan MacIsaac | L2 | `device/`, `test/device/`, drafts of `package.json`, workflows, scripts | Push, merge, edit outside its folders |
| `app-builder` | Priya Raman | L2 | `app/`, `test/app/`, the same drafts | Push, merge, edit outside its folders |
| `code-reviewer` | Wren Gallant | L2 | Reviews both builders' branches | Edit anything |
| `security-reviewer` | Iris Cormier | L3 | Security review, outside pull requests, protected drafts, agent drafts | Edit anything |
| `docs-keeper` | Felix Arsenault | L2 | `docs/`, `README.md` | Edit code, commit |
| `agent-ops-project-manager` | Hollis Byrne | AO-4 | Agent drafts in `agent-drafts/` | Draft its own or the orchestrator's files, commit |

The builders' folder names and test commands are provisional. They are set properly once `docs/TOOLCHAIN.md` is filled in.

## How work flows

1. Matt says what he wants. The orchestrator opens a draft pull request and writes the brief.
2. A builder builds on `<team>/<number>` and commits.
3. Wren reviews; Iris reviews anything touching security, packages, workflows or lock-down.
4. The orchestrator checks, pushes and marks the pull request ready. `check` must pass.
5. Matt merges.

**Agent changes:** change request, Matt approves, Hollis drafts, Iris checks, the orchestrator commits and opens the pull
request, Matt runs `npm run agents:promote` and merges.

**Protected files** (`package.json`, `.github/`, `scripts/`): drafted in `protected-drafts/`, checked by Iris, promoted by
Matt with `npm run drafts:promote`.
