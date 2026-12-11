# Lab 7: Ship it

**Time:** 2:45–2:55, wrap-up until 3:00 · [← Lab 6](6-agents-and-mcp.md) · [Overview](../README.md) · [Lab 8 →](8-challenge-round.md)

## Goal

Review the feature, open a pull request, let Copilot help review it, and merge.

## Ship the filtering feature

1. Switch back to the default agent. In the **CLI or app**, enter `/agent` and choose **Default**. In **VS Code**, choose **Agent** in the agent picker.
2. Review all the changes once more: `/diff` in the CLI, the Source Control view in VS Code, or the **Changes** panel in the app.
3. Send:

   ```plaintext
   Commit any uncommitted changes on this branch with clear commit messages.
   ```

4. Open the pull request:
   - **CLI:** `/pr create`
   - **App:** **Create PR**, or `/pr-open`
   - **VS Code:** ask `Push this branch and open a pull request with gh pr create. Reference the filtering issue so it closes on merge.`
5. Ask Copilot for a review. On the PR page, open **Reviewers** and select **Copilot**. If Copilot isn't listed, run `/review` in the CLI or app instead, or skip this step. When the comments arrive, send:

   ```plaintext
   Read the review comments on my pull request. Address the ones about correctness or accessibility, explain any you think we should skip, and push the changes.
   ```

   In the **app**, you can also use `/pr-resolve-comments`.
6. Merge:
   - **CLI:** after your review, enter `/pr agentmerge`. Copilot watches the checks and merges when they pass. It doesn't bypass required approvals, branch protection or repository settings.
   - **App:** enter `/pr-merge`. If checks fail or review comments need work, use `/pr-fix-checks` or `/pr-resolve-comments`.
   - **VS Code:** merge on GitHub, or from the GitHub Pull Requests view.
7. Confirm the PR is merged and the filtering issue is closed.

## Productivity commands worth remembering

| Need | Copilot CLI and app | VS Code |
|---|---|---|
| See how full the context window is | `/context` | Context indicator in the chat input |
| Shrink a long conversation | `/compact` | `/compact` |
| Start fresh for an unrelated task | `/clear` or `/new` | **New Chat** (**+**) |
| Switch model | `/model` | Model picker |
| Review changes before a PR | `/review` | Request **Copilot** as a PR reviewer |
| Get a second opinion on a problem | `/rubber-duck` | Ask in a new chat |
| Export a session (CLI) | `/share file` | |

## Your team playbook

Take these habits back to your team:

1. **Instructions first.** Add `.github/copilot-instructions.md` and path-specific instructions to your main repositories. `/init` gives you a start.
2. **One skill per repeatable workflow.** If you explain it twice, write it down as a skill.
3. **Plan before big changes.** Decompose into small, verifiable steps and make the decisions explicit.
4. **Prompt with goal, context, constraints and verification.**
5. **Review everything.** You own the pull request, not the agent.
6. **Share the setup.** Commit MCP configuration, skills and custom agents so the whole team gets the same tools.

## Keep your work

The workshop organization is deleted on 14 December 2026. To keep your repository, open it on GitHub and select **Fork**, with your personal account as the owner.

## Done when

- Your filtering PR is merged and the issue is closed.

## Extra challenges

- If you created the `release-notes` skill in Lab 5, ask `Write release notes for everything we merged today.`
- In the CLI, export this session with `/share file` and skim it. Which prompts would you reuse with your team?
- Take on [Lab 8: Challenge round](8-challenge-round.md).

[Lab 8: Challenge round →](8-challenge-round.md)
