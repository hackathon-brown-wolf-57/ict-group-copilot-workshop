# Lab 1: Meet your agent

**Time:** 0:40–0:45 · [← Lab 0](0-join-and-setup.md) · [Overview](../README.md) · [Lab 2 →](2-prompting-fundamentals.md)

## Goal

Start an agent session in your repository, get oriented, and let Copilot use GitHub through MCP.

## 1. Start a session

<details open>
<summary><strong>Copilot CLI</strong></summary>

1. In the codespace terminal, check that the CLI is installed:

   ```bash
   copilot --version
   ```

   If the command isn't found, install it with `npm install -g @github/copilot`.

2. Start Copilot from the repository root:

   ```bash
   copilot
   ```

3. If prompted, sign in with the device code. You can also enter `/login`.
4. When Copilot asks whether you trust the files in this folder, check that the path is your repository and select **Yes, and remember this folder for future sessions**.
5. Enter `/model` to see the available models. Keep the default unless your facilitator suggests another, and press <kbd>Esc</kbd>.
6. Enter `/help` to see the commands, then press <kbd>Esc</kbd>.

</details>

<details>
<summary><strong>VS Code</strong></summary>

1. Open the Chat view: select the Copilot icon in the title bar, or press <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows and Linux) or <kbd>⌃</kbd>+<kbd>⌘</kbd>+<kbd>I</kbd> (macOS).
2. If asked, sign in to GitHub with the same personal account.
3. In the agent picker below the chat input, choose **Agent**.
4. Open the model picker to see the available models. Keep the default unless your facilitator suggests another.

</details>

<details>
<summary><strong>GitHub Copilot app</strong></summary>

1. Start a new session on your repository (environment **This computer**, workspace **Current checkout**).
2. Keep the mode on **Interactive**.
3. Type `/` to see the available commands, and enter `/model` to see the models.

</details>

## 2. Get oriented

Send this prompt:

```plaintext
What are the key files in this project?
```

Watch how the agent explores the repository before it answers: it lists folders, reads files and then summarizes. That loop of gathering context, acting and checking is what makes it an agent rather than autocomplete.

## 3. Use GitHub through MCP

MCP (Model Context Protocol) servers give Copilot extra tools. Copilot CLI and the GitHub Copilot app include the GitHub MCP server.

1. Check which tools are available. In the CLI, enter `/mcp list` and look for the GitHub server. In VS Code, select the tools icon in the chat input.
2. Send:

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Filter assets by type and status". Give me its URL and a short summary. Don't change anything.
   ```

   In VS Code, if no GitHub tools are available, replace "Using GitHub MCP" with "Using the GitHub CLI". `gh` is installed and signed in in the codespace.

3. Open the URL and skim the issue. You'll build this feature in Lab 3.

## 4. Decide how much autonomy to give

By default Copilot asks before it runs commands or edits files outside its established permissions. That's the right default on your own machine. In a disposable codespace you can remove the prompts so you can focus on the exercises.

<details open>
<summary><strong>Copilot CLI</strong></summary>

1. Exit with `/exit`.
2. Restart with the workshop shortcut:

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

   `--enable-all-github-mcp-tools` turns on the GitHub tools that later labs use to work with issues and pull requests.

If you exit later, resume your conversation with `copilot --resume --yolo --enable-all-github-mcp-tools` and select it from the list.

</details>

<details>
<summary><strong>VS Code</strong></summary>

Use the permissions picker in the chat input:

- **Default approvals** asks before tools that need approval.
- **Bypass approvals** approves tool calls automatically but still stops when the agent needs to ask you something.
- **Autopilot** also answers its own questions and continues until the task is done.

**Bypass approvals** is a good choice for this workshop. Some options may be unavailable if your organization restricts them.

</details>

<details>
<summary><strong>GitHub Copilot app</strong></summary>

Approve tool calls as they appear, once or for the session. You'll switch between Interactive, Plan and Autopilot with `/interactive`, `/plan` and `/autopilot` in Lab 3.

</details>

> [!CAUTION]
> `--yolo` (`--allow-all-tools`, `--allow-all-paths` and `--allow-all-urls`) and automatic approvals let the agent run anything without asking. Use them only in an isolated environment such as a codespace or VM, never as your everyday default. Actions on GitHub are still real, so review before you publish or merge.

## Done when

- You have a session running in your repository.
- Copilot found the filtering issue and gave you its URL.

## Extra challenges

Ahead of the agenda? Try these:

- Ask Copilot how assets are stored and how a fault report is validated and saved, then compare its answer with `README.md`.
- Ask for a Mermaid diagram of how the home page gets its asset data, and check the diagram against the code.
- Peek at the industrial track: ask Copilot to explain the state machine in `industrial/lock-gate/FB_LockGate.st` in plain language, without changing anything. You can take it further in the [industrial level of Lab 8](8-challenge-round.md#industrial-level-lock-gate-traceability-45-minutes-or-more).
- Ask which checks you should run before you open a pull request in this repository, and where that's documented.

[Next: Lab 2, Prompting fundamentals →](2-prompting-fundamentals.md)
