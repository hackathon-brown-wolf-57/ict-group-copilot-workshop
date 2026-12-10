# Lab 8: Stretch exercises

[← Lab 7](7-ship-it-and-wrap-up.md) · [Overview](../README.md)

Finished early, or want to keep going after the workshop? Pick an issue in your repository and use the full loop: plan, build, review, QA and pull request.

| Issue | Suggested focus |
|---|---|
| Search roles by title | Plan first, then let your QA agent verify it |
| Sort roles | Write a precise prompt: default order, tie-breaks and tests |
| Show role metadata on detail pages | Ask before you change: find the detail page first |
| Add department pages | Decompose a multi-page feature |
| Add a careers summary | Reuse the helpers in `src/lib/` |
| Paginate roles | Make it work together with your filters |
| Document and apply coding standards | Combine instructions and a skill |
| Add a high-contrast mode toggle | Use Playwright MCP for visual checks |

## Go further

- **`/fleet`** (CLI and app) splits independent subtasks across subagents that work in parallel.
- **`/worktree`** (CLI) isolates a separate task in its own Git worktree.
- **`/delegate`** (CLI) hands a task to Copilot cloud agent, which works in the background and opens a pull request. You can also assign an issue to Copilot on GitHub. Both need the cloud agent to be enabled for the organization.
- **GitHub Copilot app:** start a session in the **Cloud** environment. Cloud sessions can't preview the site in a browser.
- **Switch surface:** repeat a lab in a different surface and compare the experience.
