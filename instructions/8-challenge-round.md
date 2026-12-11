# Lab 8: Challenge round

**Time:** whenever you're ahead of the agenda, and after the workshop · [← Lab 7](7-ship-it-and-wrap-up.md) · [Overview](../README.md)

## Goal

Put everything together on your own. Your repository has more issues than the core labs use. Pick a level, timebox it, and run the full loop: prompt or plan, build, review, QA and pull request.

## Ground rules

- Start every challenge on a new branch from an up-to-date `main`, in a new conversation: `/new` in the CLI, **New Chat** (**+**) in VS Code, a new session in the app.
- Use **Plan** mode for anything that touches more than a couple of files.
- Review every diff, run your QA agent before you open a pull request, and keep each pull request to one issue.
- Count your follow-up prompts. Fewer corrections means a better first prompt or plan.

## Level 1: One precise prompt (about 15 minutes)

**Issue:** Sort roles

Build it with one well-specified prompt in Interactive mode, without plan mode. Use your rewritten sorting prompt from the [Lab 2 prompt makeover](2-prompting-fundamentals.md#8-prompt-makeover-while-the-checks-run), or write a new one with a goal, context, constraints and verification. Sorting must work together with your filters.

**Done when** the checks pass and your PR is merged after no more than two follow-up prompts.

## Level 2: The full loop (about 30 minutes)

**Issue:** Search roles by title, or Paginate roles

1. Reference the issue and plan it in **Plan** mode. Make "How does this work together with the filters?" one of the decisions.
2. Build on autopilot, then review the diff.
3. Run your QA agent against the issue and fix what it finds.
4. Ship it with a pull request.

**Done when** your QA agent reports every acceptance criterion as pass and the PR is merged.

## Level 3: Decompose and run in parallel (45 minutes or more)

**Issue:** Add department pages

1. Break the issue into sub-issues, as in the [Lab 3 extra challenge](3-plan-and-decompose.md#extra-challenges), if you haven't already.
2. Build the independent sub-issues in parallel:
   - **CLI or app:** start your prompt with `/fleet` so Copilot splits the work across subagents that run in parallel, for example `/fleet Implement the sub-issues of "Add department pages" that don't depend on each other.`
   - **CLI:** use `/delegate` to hand one sub-issue to Copilot cloud agent, which works in the background and opens a pull request. This needs the cloud agent to be enabled for the organization.
   - **App:** start a session in the **Cloud** environment for one sub-issue.
   - **VS Code:** work through the sub-issues one conversation at a time.
3. Review and merge the pull requests one at a time.

**Done when** each department has its own page and role cards link to it.

## Level 4: Build for your team (open-ended)

**Issue:** Document and apply coding standards, or your own idea

- Combine instructions and a skill to document the coding standards in this repository and apply them, as the issue asks.
- Or build a skill or custom agent for a workflow from your own team, such as pull request descriptions, architecture decision records or a code review checklist, and test it in this repository. Don't use company code or data: this repository is public.

**Done when** a colleague could use your skill or agent without asking you how it works.

## All issues

| Issue | Suggested focus |
|---|---|
| Search roles by title | Level 2: the full loop |
| Sort roles | Level 1: one precise prompt |
| Show role metadata on detail pages | Ask before you change: find the detail page first |
| Add department pages | Level 3: decompose and run in parallel |
| Add a careers summary | Reuse the helpers in `src/lib/` |
| Paginate roles | Level 2: make it work together with your filters |
| Document and apply coding standards | Level 4: combine instructions and a skill |
| Add a high-contrast mode toggle | Check contrast and keyboard use with Playwright MCP |

## Go further

- **`/worktree`** (CLI) creates a separate Git worktree for a task, so two tasks don't touch the same files.
- **Assign an issue to Copilot** on GitHub to have Copilot cloud agent work on it and open a pull request. This also needs the cloud agent to be enabled for the organization.
- **GitHub Copilot app:** sessions in the **Cloud** environment can't preview the site in a browser.
- **Switch surface:** repeat a lab in a different surface and compare the experience.
