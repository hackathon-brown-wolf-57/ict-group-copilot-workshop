# Cheat sheet

[Overview](README.md) · [Stack starters](stack-starters.md)

| Task | Copilot CLI | VS Code | GitHub Copilot app |
|---|---|---|---|
| Start | `copilot` (workshop: `copilot --yolo --enable-all-github-mcp-tools`) | Chat view: <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> or <kbd>⌃</kbd>+<kbd>⌘</kbd>+<kbd>I</kbd> | **+** for a new session |
| Resume a conversation | `copilot --resume` | Chat history in the Chat view | Pick it in the sessions list |
| Plan mode | <kbd>Shift</kbd>+<kbd>Tab</kbd> until **Plan** | **Plan** agent | `/plan` |
| Autopilot | <kbd>Shift</kbd>+<kbd>Tab</kbd> until **Autopilot** | Permissions picker: **Autopilot** | `/autopilot` |
| Back to interactive | <kbd>Shift</kbd>+<kbd>Tab</kbd> | **Agent** with **Default approvals** | `/interactive` |
| Reference an issue | <kbd>Tab</kbd> twice, <kbd>A</kbd>, highlight, <kbd>C</kbd> | Paste the issue URL | `#` |
| Reference a file | `@path/to/file` | `#file`, or drag the file into the chat | `@` |
| Review changes | `/diff` | Changed files in the response, or Source Control | **Changes** panel |
| Reload skills | `/skills reload` | Automatic; check **Chat: Open Customizations** | `/skills reload` |
| Add an MCP server | `/mcp add` | **MCP: Add Server** | **Customize** > **MCP servers** |
| List MCP servers | `/mcp list` | `.vscode/mcp.json`, or the tools icon in the chat input | **Customize** > **MCP servers** |
| Choose an agent | `/agent` | Agent picker | `/agent` |
| Context usage | `/context` | Context indicator in the chat input | `/context` |
| Compact the conversation | `/compact` | `/compact` | `/compact` |
| New conversation | `/new` or `/clear` | **New Chat** (**+**) | New session |
| Change model | `/model` | Model picker | `/model` |
| Create a pull request | `/pr create` | Ask the agent to run `gh pr create`, or use the GitHub Pull Requests view | **Create PR** or `/pr-open` |
| Merge | `/pr agentmerge` | Merge on GitHub | `/pr-merge` |
| Code review | `/review` | Request **Copilot** as a reviewer on the PR | `/review` |
| Generate instructions | `/init` | **Chat: Open Customizations** > **Instructions** | `/init` |
| Run subtasks in parallel | `/fleet` followed by your prompt | | `/fleet` followed by your prompt |
| Hand a task to Copilot cloud agent | `/delegate` followed by your prompt | Assign the issue to **Copilot** on GitHub | A session in the **Cloud** environment |

## Prompt pattern

| Part | Ask yourself |
|---|---|
| **Goal** | What outcome do I want? |
| **Context** | What should the agent use or look at? |
| **Constraints** | What must not change? |
| **Verification** | How will we both know it's done? |

## Where things live

| What | Repository | Personal |
|---|---|---|
| Instructions | `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md`, `AGENTS.md` | Your user settings |
| Skills | `.github/skills/<name>/SKILL.md` | `~/.copilot/skills/` |
| Custom agents | `.github/agents/<name>.agent.md` | Your user settings |
| MCP servers | `.vscode/mcp.json` (VS Code) | `/mcp add` (CLI), **Customize** (app) |
