# Lab 3: Plan and decompose a feature

**Time:** 1:10–1:40 · [← Lab 2](2-prompting-fundamentals.md) · [Overview](../README.md) · [Lab 4 →](4-custom-instructions.md)

## Goal

Use plan mode to turn the issue **Filter assets by type and status** into small, verifiable steps, then let the agent build it while you stay in control.

> [!IMPORTANT]
> Labs 3 to 7 continue the same conversation on the `asset-filters` branch. Stay on the same surface, and don't merge until Lab 7.

## Modes

| Mode | What the agent does | Copilot CLI | VS Code | GitHub Copilot app |
|---|---|---|---|---|
| **Interactive** | Works with you step by step | <kbd>Shift</kbd>+<kbd>Tab</kbd> until no mode shows | **Agent** with **Default approvals** | `/interactive` |
| **Plan** | Researches and writes a plan; doesn't edit project files | <kbd>Shift</kbd>+<kbd>Tab</kbd> until **Plan** shows | **Plan** agent | `/plan` |
| **Autopilot** | Works autonomously until the task is done | <kbd>Shift</kbd>+<kbd>Tab</kbd> until **Autopilot** shows | **Agent** with **Autopilot** permissions | `/autopilot` |

## 1. Start from the issue

1. Make sure your Lab 2 PR is merged.
2. Start a fresh conversation: in the **CLI** enter `/new`, in **VS Code** select **New Chat** (**+**), in the **app** start a new session.
3. Send:

   ```plaintext
   Switch to main, pull the latest changes, and create a new branch named asset-filters.
   ```

4. Add the issue to your prompt:

<details open>
<summary><strong>Copilot CLI</strong></summary>

1. Press <kbd>Tab</kbd> twice to open the **Issues** tab.
2. Press <kbd>A</kbd> to show all issues.
3. Use the arrow keys to highlight **Filter assets by type and status**.
4. Press <kbd>C</kbd> to add it to your prompt and return to the session. The prompt now starts with `#7` or a similar number.

</details>

<details>
<summary><strong>VS Code</strong></summary>

Copy the issue URL from your repository's **Issues** tab and paste it at the start of your prompt. Copilot can read public issues with its fetch tool or `gh`. If it can't, paste the issue text instead.

</details>

<details>
<summary><strong>GitHub Copilot app</strong></summary>

Type `#` and choose **Filter assets by type and status**.

</details>

## 2. Plan and decompose

1. Switch to **Plan** mode (see the table).
2. After the issue reference, send:

   ```plaintext
   Create a plan for implementing this feature. Break it into small steps that can each be verified, list the decisions you need from me, and say how each step will be tested.
   ```

3. Answer Copilot's questions about how filtering should behave. There are no wrong answers: you decide, for example, whether a filter allows one value or several, and how the filters combine.
4. Review the plan. In the CLI, press <kbd>Ctrl</kbd>+<kbd>E</kbd> to expand it. Check it against the acceptance criteria in the issue.
5. Ask Copilot to revise anything that doesn't match your decisions. If a step is vague, such as "implement filtering", ask Copilot to split it.

> [!TIP]
> Decomposition is the skill to practise here. A good plan has steps small enough to review, explicit decisions and a check for every step. The same habit makes all your prompts better.

> [!NOTE]
> **The plan is your design record.** In vital infrastructure and other regulated work, reviewers and auditors want to know what was decided and why. An approved plan with explicit decisions is that record. Keep it with the work, for example by asking Copilot to summarize the decisions in the pull request description in Lab 7.

## 3. Build

<details open>
<summary><strong>Copilot CLI</strong></summary>

Select **Accept plan and build on autopilot (recommended)**, or the similarly labelled option in your version. The indicator below the prompt shows **Autopilot**.

</details>

<details>
<summary><strong>VS Code</strong></summary>

Select **Start Implementation** below the plan to hand it to the Agent. If it's available, set the permissions picker to **Autopilot** or **Bypass approvals**; otherwise approve tool calls as they come.

</details>

<details>
<summary><strong>GitHub Copilot app</strong></summary>

Select **Accept plan and build on autopilot**, or the similarly labelled option.

</details>

Watch Copilot work through the plan, write code and run the tests. This takes several minutes. If it reports missing dependencies or a port conflict, fix that first.

## 4. Review and try it

1. Switch back to **Interactive** (see the table).
2. Review the changes: in the **CLI** enter `/diff`, in **VS Code** open the changed files or the Source Control view, in the **app** open the **Changes** panel. Compare them with the issue and your decisions.
3. Ask Copilot to fix any failing checks.
4. Send:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

5. Filter by type, by status and by both. Reset the filters, and pick a combination with no results to see the empty state.
6. Send `Stop the development server you started.`

> [!IMPORTANT]
> Don't open a pull request yet. You'll improve this branch in Labs 4 to 6 and ship it in Lab 7.

## Done when

- Filtering works in the browser and the checks pass.

## Extra challenges

Ahead of the agenda? Try these:

- Ask `Which parts of the plan changed during implementation, and why?`
- Ask Copilot to add a test for any acceptance criterion that isn't covered yet.
- **Decompose an epic.** Practise on a bigger issue in a second session, so your filtering plan stays intact:
  - **CLI:** open a second terminal (**+** in the terminal panel) and run `copilot --yolo --enable-all-github-mcp-tools`. You can do this while autopilot is still building.
  - **VS Code:** after the build finishes, select **New Chat** (**+**). Return to your Lab 3 conversation from the chat history afterwards.
  - **App:** start a second session on the same repository.

  Switch the new session to **Plan** mode and send:

  ```plaintext
  Read the issue "Add asset-type pages" in this repository. Break it into three to five sub-issues that can each be built, reviewed and merged on their own. For each one, give a title, acceptance criteria, the files likely to change and how it will be tested. Say which sub-issues can be built in parallel. Don't change any files.
  ```

  Compare the result with how you would have split it. If you're happy with it, ask Copilot to create the sub-issues on GitHub and link them to the original issue. You can build them in [Lab 8](8-challenge-round.md).

[Next: Lab 4, Custom instructions →](4-custom-instructions.md)
