# Lab 6: MCP and a custom QA agent

**Time:** 2:25–2:45 · [← Lab 5](5-skills.md) · [Overview](../README.md) · [Lab 7 →](7-ship-it-and-wrap-up.md)

## Goal

Give Copilot a browser with the Playwright MCP server, then create a QA agent that checks the feature against its issue.

## 1. Add the Playwright MCP server

Every surface uses the same command:

```plaintext
npx -y @playwright/mcp@latest --headless --no-sandbox
```

<details open>
<summary><strong>Copilot CLI</strong></summary>

1. Enter `/mcp add`.
2. For the name, enter `playwright`, then press <kbd>Tab</kbd>.
3. Confirm the server type **STDIO** with <kbd>Enter</kbd>, then press <kbd>Tab</kbd>.
4. Paste the command above.
5. Press <kbd>Ctrl</kbd>+<kbd>S</kbd> to save, then <kbd>Esc</kbd>.
6. Enter `/mcp list` and check that `playwright` is listed.

</details>

<details>
<summary><strong>VS Code</strong></summary>

1. Run **MCP: Add Server** from the Command Palette and choose **Command (stdio)**.
2. Paste the command, name the server `playwright` and choose **Workspace**. VS Code saves it in `.vscode/mcp.json`, so your team can get it too.
3. Start the server from `.vscode/mcp.json` and trust it when asked.

</details>

<details>
<summary><strong>GitHub Copilot app</strong></summary>

Open **Customize** > **MCP servers** and add a local (stdio) server named `playwright` with the command above.

</details>

## 2. Let Copilot test in a browser

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

## 3. Create a QA agent

A custom agent is a specialized version of Copilot defined in a Markdown profile: its purpose, its instructions and, optionally, which tools it may use.

1. Send:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each acceptance criterion as pass, fail, or blocked, with evidence for each verdict: the test that covers it, command output, or a screenshot. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

2. Open `.github/agents/qa.agent.md`. The `description` in the frontmatter is required and tells you and Copilot what the agent is for; `name` is optional. Change anything you disagree with.

## 4. Run the QA agent

1. Select the agent. In the **CLI or app**, enter `/agent QA`. A new agent may not appear in the list yet, but the command still activates it. In **VS Code**, choose **QA** in the agent picker; if it isn't listed, run **Developer: Reload Window**.
2. Send:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Read the pass, fail or blocked report. Let the agent add missing tests if you agree. It should ask before it touches implementation code.

> [!NOTE]
> **Evidence, not opinions.** A verdict that names the test, output or screenshot behind it can be checked by someone else. In vital infrastructure and other regulated work, for example under NIS2 or a secure development process such as IEC 62443-4-1, reviewers expect that kind of evidence for every requirement. Keep the report: it goes into your pull request in Lab 7.

## 5. Iterate until it's ready

Agents rarely get everything right the first time. Work in short loops: fix one thing, verify it, repeat.

1. If every acceptance criterion passed, give the QA agent a harder job first:

   ```plaintext
   Use Playwright MCP to check the filters with the keyboard only, and check that the number of matching assets is announced as our accessibility instructions require. Report pass, fail or blocked with evidence.
   ```

2. Switch back to the default agent. In the **CLI or app**, enter `/agent` and choose **Default**. In **VS Code**, choose **Agent** in the agent picker.
3. Send:

   ```plaintext
   Fix the most important failed item from the QA report. Keep the change small, add or update a test that proves the fix, and run the relevant checks.
   ```

4. Select the QA agent again and ask it to check that item. Repeat while you have time.

## Done when

- Copilot checked the feature in a real browser through Playwright MCP.
- Your QA agent produced a pass, fail or blocked report.
- You fixed at least one finding and the QA agent confirmed the fix.

## Extra challenges

Ahead of the agenda? Try these:

- Ask Copilot to use Playwright MCP to take screenshots of the home page at 375 and 1280 pixels wide and describe any layout problems.
- In VS Code, commit `.vscode/mcp.json` so the whole team gets the same MCP servers.
- In VS Code, add the GitHub MCP server: run **MCP: Add Server**, choose **HTTP** and enter `https://api.githubcopilot.com/mcp/`. Then ask about the open issues in your repository without using `gh`.

[Next: Lab 7, Ship it →](7-ship-it-and-wrap-up.md)
