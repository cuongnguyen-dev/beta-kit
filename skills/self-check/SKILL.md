---
name: self-check
description: Check the whole ticket before opening a PR - tests, an independent review by subagent, a run on the device, and each acceptance criterion
argument-hint: [plan-path] [review=full|quick|off]
disable-model-invocation: true
---

Step 4 of the workflow. Verify everything you can yourself; ask the Dev only for what you cannot do, and say why. Change nothing in this skill except the report file.

Language: reply in the language the Dev writes in, and fill in templates and reports in that language unless the Dev asks otherwise.

Arguments: $ARGUMENTS

Review level: `review=` in the arguments; otherwise the output of `printenv BETA_KIT_REVIEW`; otherwise `full`. Any other value: ask the Dev.

Plan: the path in the arguments (if none, find the plan in `plans/` whose name starts with the ticket key in the branch name; if none or several match, list `plans/` and ask the Dev; a small ticket has no plan)

## 1. Scope

- Look at the branch diff against the base branch (work it out from git; ask only if you cannot tell): code ticket, documentation ticket, or both.
- **First run** on a ticket (no `plans/<KEY>-self-check.md` yet): check everything. **Later runs:** read that report; check only what changed since the commit it records and the issues it reported. Do not start over.

## 2. Checks

1. **Code ticket:** run lint, build and the full unit test suite from `CLAUDE.md`, each as its own command, reading results and baselines as "Verify it yourself" in the [implement skill](../implement/SKILL.md) says (read that file first if it is not already in this session).
2. **Independent review by subagent** (fresh context; give it only the plan path, the base branch and read access to the repo, none of your notes). The review level decides what runs:
   - `full`: code ticket, run the `beta-kit:code-reviewer` and `beta-kit:test-reviewer` agents in parallel; documentation ticket, the review below.
   - `quick`: code ticket, `beta-kit:code-reviewer` only; documentation ticket, the review below.
   - `off`: no subagent review. If the diff touches payment, sign-in, user data, database migrations or revenue tracking, say so once and suggest `review=quick`; run it only if the Dev says yes.
   - Documentation ticket review: statements that are wrong or broader than the code supports; contradictions between files; behaviour claims without a label (device / code / not verified). Re-check `file:line` references and re-run searches for the statements the reader will rely on; not every line.
   - Do not change the working tree, including temporary test code, while a subagent is reviewing.
   - Do not dismiss a subagent finding; report it as is. If you re-checked and the subagent is wrong, put your evidence next to it and let the Dev decide.
   - The agents report in English. Write their findings into the report in the Dev's language, keeping `file:line`, code names and quoted text as they are.
   - If an agent cannot run (not installed, an error, or no report back), do not count the review as done. Write `not run: <agent>, <reason>` on the review line of the report, tell the Dev, and offer to run it again or to do that review in this session with the agent's own instructions. With `full`, say which agent did run.
3. **Device:** `adb devices`. If a device is connected, install the debug build and run every scenario in the plan's checks plus every "not verified" item that can be run; save screenshots to `plans/screenshots/`. Follow the device rules in the [implement skill](../implement/SKILL.md).
4. **Secrets:** search the diff for keys, tokens, passwords and user data.

## 3. Report

Order by impact, not as a flat list:

```
Ticket type, run number: <...>
Checked at: commit <git rev-parse HEAD> · uncommitted: <files from git status --porcelain, or "none">
Lint / build / unit tests: <result> or "n/a: <reason>"
Review by subagent: full / quick / off — set by argument / BETA_KIT_REVIEW / default · not run: <agent, reason>, if any

Acceptance criteria:
  AC1 <verbatim> → met / not met / needs someone else — <evidence or what is missing>

Must fix (blocks an AC, or wrong content the reader will rely on): <list>
Should fix (contradictions, outside the plan): <list>
Minor (line numbers off, wording): <count only>

On device: <scenario → reproduced / not reproduced / could not run, screenshots>
Secrets: <...>
Needs the Dev: <what — why I could not do it myself>
```

Save the report to `plans/<KEY>-self-check.md`, replacing the previous one (no ticket key: use the branch name). It is git-ignored; `/beta-kit:pr` and the next run read it.

## 4. When to stop

An AC is "met" only when the behaviour itself was exercised in this run, or in an earlier run whose report names the commit and no file that behaviour depends on has changed since; seeing a label or a request go out is not enough. Mark an AC "needs someone else" only when neither you nor the Dev can verify it by any available means, including test configuration, and name who will do it and when. A task ticked with an unmet done condition counts as not met.

The ticket is ready for the Dev to open a PR when "Must fix" is empty and every AC is "met" or "needs someone else". The "Minor" list does not have to reach zero. State this conclusion at the end of the report.
