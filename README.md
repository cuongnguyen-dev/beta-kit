# beta-kit

Team Beta's workflow kit for Claude Code: four skills that take an Android ticket from Jira to a pull request description.

| Step | Command | What it does |
| --- | --- | --- |
| 1–2 | `/beta-kit:ticket PROJ-123` | Reads the ticket, confirms the deliverable with the Dev, drafts the plan |
| 3 | `/beta-kit:implement T01` | Does one task from the plan and verifies it (tests, device) |
| 4 | `/beta-kit:self-check` | Checks the whole ticket: tests, independent review, device, each acceptance criterion |
| 5 | `/beta-kit:pr` | Writes the PR description from the plan and the self-check report |

A fifth skill, `/beta-kit:feedback`, sends a fix for the kit itself back as a pull request.

In Vietnamese: a 53-second overview video of the flow, [docs/flow-tong-quan.mp4](docs/flow-tong-quan.mp4), and the full write-up of the process (why each step exists, roles, risks), [docs/Quy-trinh-team-Beta-dung-Claude-Code.pdf](docs/Quy-trinh-team-Beta-dung-Claude-Code.pdf).

Typing `/ticket` is enough for Claude Code to suggest the full name.

## Install the plugin (once per machine)

```bash
claude plugin marketplace add cuongnguyen-dev/beta-kit
claude plugin install beta-kit@beta-kit
```

Restart Claude Code. Typing `/` should list `beta-kit:ticket`, `implement`, `self-check`, `pr` and `feedback`.

## Connect Jira and Figma (once per machine)

- Jira (optional): `claude mcp add --scope user --transport http atlassian https://mcp.atlassian.com/v2/mcp`, then run `/mcp` to sign in.
- Figma (required for any ticket that changes UI): `claude mcp add --scope user --transport http figma https://mcp.figma.com/mcp` (or, with the Figma desktop app's MCP server enabled, `claude mcp add --scope user --transport http figma-desktop http://127.0.0.1:3845/mcp`), then run `/mcp` to sign in. Give Claude the Figma link of the frame with the ticket. Claude takes designs and assets only from Figma. It reads the design once at `/beta-kit:ticket` and saves it to `plans/figma/<KEY>/`, so later sessions work from that copy and need Figma only for a missing asset or a changed frame; when the server is not connected then, it stops and asks you, and it never guesses or draws one.

## Set up an app repo (once per repo)

1. Copy [templates/settings.json](templates/settings.json) to `.claude/settings.json` in the app repo and commit it. If the repo already has that file, merge the `deny`, `ask` and `allow` lists and the two plugin keys into it instead of overwriting. The file holds the permission rules, which a plugin cannot ship, and registers the kit so Claude Code offers the plugin to teammates who open the repo.
2. `CLAUDE.md`: if the repo has none, run `/init` and then add the "Workflow" section from [templates/CLAUDE.md](templates/CLAUDE.md). Fill in the real build, debug-install, lint and test commands.
3. Add the project's own secret files to the `deny` list. If the repo's Gradle commands differ from the `allow` list (for example `./gradlew :app:assembleDebug`), change the list to match.
4. Add `plans/screenshots/`, `plans/figma/` and `plans/*-self-check.md` to `.gitignore`: plans are committed with the code; test screenshots (attached to the PR), the saved Figma design and self-check reports are not.

## Use

| Step | Command | What the Dev does |
| --- | --- | --- |
| 1–2 | `/beta-kit:ticket PROJ-123` (turn on plan mode first) | Confirm the deliverable, take questions to the ticket owner, approve the plan |
| 3 | `/beta-kit:implement T01`, `T02`, ... | Read the diff and commit after each task |
| 4 | `/beta-kit:self-check` | Connect a device before running; do what Claude asks for |
| 5 | `/beta-kit:pr` | Re-read the diff and open the PR |

- Put the ticket key in the branch name (`feature/PROJ-123-short-name`); the skills use it to find the plan in `plans/`.
- Claude cannot run `git push` (denied in `settings.json`) and asks before uninstalling the app, clearing its data, changing permissions or system settings over adb. The Dev pushes and opens the PR.
- Small ticket (one sentence describes the whole change): do it directly, then `/beta-kit:self-check` and `/beta-kit:pr`.
- Run `/clear` when `/context` is past half, or when Claude starts forgetting conventions.
- Connect a device over adb and sign in to the app once yourself, so Claude can verify on it.

## Agents in the kit

The skills call three read-only agents; you can also ask Claude to run one directly.

| Agent | Called by | What it does |
| --- | --- | --- |
| `beta-kit:reuse-finder` | `implement` | Finds existing code, resources and libraries before a task writes anything new. Runs on a small, fast model. |
| `beta-kit:code-reviewer` | `self-check` | Reviews the diff against the plan, for typical AI-written bugs and for Android problems (Compose, View/XML, lifecycle, manifest, build). |
| `beta-kit:test-reviewer` | `self-check` | Finds tests weakened to pass, tests that check nothing, and AC without tests. |

## Turn the subagent review down

`/beta-kit:self-check` runs two read-only review agents, `code-reviewer` and `test-reviewer`. They cost tokens and a few minutes. Choose the level:

| Level | What runs |
| --- | --- |
| `full` (default) | both agents, in parallel |
| `quick` | `code-reviewer` only |
| `off` | no subagent review; lint, build, tests and the device run still happen |

- One run: `/beta-kit:self-check review=quick`.
- Your default in one repo: add `"env": { "BETA_KIT_REVIEW": "quick" }` to `.claude/settings.local.json` (not committed). For every repo, put it in `~/.claude/settings.json`. Restart Claude Code after changing it.
- The team default for a repo: the same `env` key in the committed `.claude/settings.json`.

The level is written in the self-check report and the PR description, so the reviewer knows. With `off`, Claude still warns when the diff touches payment, sign-in, user data, migrations or revenue tracking.

## After each ticket

Before clearing the session, run `/beta-kit:feedback`. Claude lists what went wrong or had to be redone, sorted into three groups: true for every project (change a skill), true for this project only (add to "Lessons" in `CLAUDE.md`), happened once (drop). Review the list before anything is edited.

For an item in the first group, Claude prepares the fix in your fork of the kit (cloned to `~/.beta-kit-fork`, needs the `gh` CLI) and prints one command; you run it to push and open the pull request. The kit repo is public: read the description before you send it. To send one specific problem at any time: `/beta-kit:feedback <what went wrong>`.

## Update

```bash
claude plugin marketplace update beta-kit
claude plugin update beta-kit@beta-kit
```

Or turn on auto-update: `/plugin` → Marketplaces → beta-kit. Every commit on `master` is a new version.

## Improve the kit

Found something a skill gets wrong on every project? Run `/beta-kit:feedback` from the app repo, or make the change by hand: see [CONTRIBUTING.md](CONTRIBUTING.md).
