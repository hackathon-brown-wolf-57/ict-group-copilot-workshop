# Lab 2: Prompting fundamentals and your first pull request

**Time:** 0:45–1:05 · [← Lab 1](1-meet-your-agent.md) · [Overview](../README.md) · [Lab 3 →](3-plan-and-decompose.md)

## Goal

See how the quality of a prompt changes the result, then make a small change, review it and ship it as a pull request.

## The anatomy of a good prompt

| Part | Question it answers | Example |
|---|---|---|
| **Goal** | What outcome do you want? | Show each job's location on the role cards |
| **Context** | What should the agent use? | The existing location in the job data, the list page |
| **Constraints** | What must not change? | Keep the card layout as it is |
| **Verification** | How do you both know it's done? | Update the tests and run the relevant checks |

## 1. Ask before you change

Agents are just as useful for understanding code as for writing it. Send:

```plaintext
Where are the role cards on the list page rendered, and which tests check what a card shows? Don't change anything.
```

You should hear about `src/components/RoleCard.astro` and `e2e-tests/home.spec.ts`.

## 2. Try a vague prompt (observe only)

1. Switch to a mode that can't edit files:
   - **CLI:** press <kbd>Shift</kbd>+<kbd>Tab</kbd> until the indicator below the prompt shows **Plan**.
   - **VS Code:** choose **Plan** in the agent picker.
   - **App:** enter `/plan`.
2. Send:

   ```plaintext
   Add locations to the cards.
   ```

3. Read the response. Which cards did it pick? Which data? Did it mention tests? Every gap in a prompt is a decision the agent makes for you.
4. Don't build it. If Copilot offers to start, decline or press <kbd>Esc</kbd>. Then switch back: in the **CLI** press <kbd>Shift</kbd>+<kbd>Tab</kbd> until the indicator no longer shows Plan or Autopilot, in **VS Code** choose **Agent**, in the **app** enter `/interactive`.

## 3. Write a specific prompt

1. Create a branch:

   ```plaintext
   Create and switch to a new branch named role-locations.
   ```

2. Send a prompt with all four parts:

   ```plaintext
   Show each job's location as a label in the role cards on the list page. Use the existing location from the job data. Keep the card layout as it is, update the tests for the new behavior, and run the relevant checks.
   ```

## 4. Review the change

- **CLI:** enter `/diff`, inspect every changed file and press <kbd>Esc</kbd> to close.
- **VS Code:** open each changed file listed in the chat response and choose **Keep** or **Undo**, or use the Source Control view.
- **App:** open the **Changes** panel.

Check that:

- `src/components/RoleCard.astro` now shows the location.
- `e2e-tests/home.spec.ts` changed. The starter test asserted that locations such as "Remote (US & Canada)" do **not** appear on cards, so it had to be updated.
- Copilot ran the checks and they pass.

## 5. Iterate

If something isn't right, ask for a specific change rather than starting over. For example:

```plaintext
Make the location label match the style of the existing tags on the card. Keep the change small and run the checks again.
```

## 6. See it running

```plaintext
Start the app so I can inspect the location-label change in my browser. Tell me the URL and leave the server running.
```

Open the URL. In a codespace, use forwarded port 4321 in the **Ports** panel. When you're done:

```plaintext
Stop the development server you started.
```

## 7. Commit and open a pull request

```plaintext
Commit the reviewed location-label changes with an appropriate commit message.
```

Then open a pull request:

- **CLI:** enter `/pr create`. Copilot pushes the branch, creates the PR and shows its URL.
- **App:** select **Create PR**, or enter `/pr-open`.
- **VS Code:** ask `Push this branch and open a pull request with gh pr create.`, or use **Create Pull Request** in the GitHub Pull Requests view.

## 8. Merge

1. Open the PR on GitHub and read the **Files changed** tab. The **Run tests** checks take a few minutes. If you're short on time, you can merge before they finish.
2. Select **Merge pull request** > **Confirm merge**.
3. Update `main` in your environment, or ask Copilot to do it:

   ```bash
   git checkout main
   git pull --ff-only
   ```

## Done when

- Role cards show the location, the checks pass and your PR is merged.

## Finish early?

- Before merging, run `/review` (CLI or app) or request **Copilot** as a reviewer on the PR.
- Ask Copilot to explain the diff as if it were reviewing a colleague's PR.

[Next: Lab 3, Plan and decompose →](3-plan-and-decompose.md)
