# Lab 2: Prompting fundamentals and your first pull request

**Time:** 0:45–1:10 · [← Lab 1](1-meet-your-agent.md) · [Overview](../README.md) · [Lab 3 →](3-plan-and-decompose.md)

## Goal

See how the quality of a prompt changes the result, then make a small change, review it and ship it as a pull request.

## The anatomy of a good prompt

| Part | Question it answers | Example |
|---|---|---|
| **Goal** | What outcome do you want? | Show each asset's location on the asset cards |
| **Context** | What should the agent use? | The existing location in the asset data, the list page |
| **Constraints** | What must not change? | Keep the card layout as it is |
| **Verification** | How do you both know it's done? | Update the tests and run the relevant checks |

## 1. Ask before you change

Agents are just as useful for understanding code as for writing it. Send:

```plaintext
Where are the asset cards on the list page rendered, and which tests check what a card shows? Don't change anything.
```

You should hear about `src/components/AssetCard.astro` and `e2e-tests/home.spec.ts`.

Now point Copilot at an exact file instead of letting it search. In the CLI and the app, type `@` and pick the file. In VS Code, type `#` and pick the file in place of `@src/lib/assets.ts`.

```plaintext
Explain what @src/lib/assets.ts does and which pages and tests use it. Don't change anything.
```

Pointing at files keeps the agent focused, which matters more as repositories grow.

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
   Create and switch to a new branch named asset-locations.
   ```

2. Send a prompt with all four parts:

   ```plaintext
   Show each asset's location as a label in the asset cards on the list page. Use the existing location from the asset data. Keep the card layout as it is, update the tests for the new behavior, and run the relevant checks.
   ```

## 4. Review the change

- **CLI:** enter `/diff`, inspect every changed file and press <kbd>Esc</kbd> to close.
- **VS Code:** open each changed file listed in the chat response and choose **Keep** or **Undo**, or use the Source Control view.
- **App:** open the **Changes** panel.

Check that:

- `src/components/AssetCard.astro` now shows the location.
- `e2e-tests/home.spec.ts` changed. The starter test asserted that locations such as "Rotterdam, Zuid-Holland" do **not** appear on cards, so it had to be updated.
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

## 8. Prompt makeover (while the checks run)

The **Run tests** checks on your PR take a few minutes. Use the time to practise: rewrite each prompt below with a goal, context, constraints and verification.

1. `Add sorting.`
2. `Fix the fault-report form.`
3. `Write some tests.`

Then switch to **Plan** mode (see step 2), send your sorting prompt and compare the plan with what you got for `Add locations to the cards.` Don't build it: keep the prompt for [Lab 8](8-challenge-round.md). Switch back afterwards.

<details>
<summary>Example rewrites</summary>

1. `Add a sort control to the asset list on the home page so operators can sort by name (A–Z and Z–A), by last inspection (newest and oldest first) and by availability (lowest first, so problem assets surface quickly). Keep newest inspection first as the default. Put the sorting logic in a pure helper in src/lib/ with unit tests, give the control a visible label and data-testid="asset-sort", and add Playwright tests for one name sort and one inspection-date sort. Run the quality checks.`
2. `Review the fault-report form on the asset detail pages against .github/instructions/ui.instructions.md. List gaps in labels, required fields and validation messages in priority order, with the file for each. Don't change anything yet.`
3. `Find the edge cases in src/lib/assets.ts that the existing unit tests don't cover, such as assets inspected on the same day, and add tests for them following .github/instructions/unit-tests.instructions.md. Don't change the helpers. Run npm run test:unit and list the cases you added.`

The second rewrite asks for a review instead of a fix: when you don't know yet what's wrong, ask before you change.

</details>

## 9. Merge

1. Open the PR on GitHub and read the **Files changed** tab. If the checks are still running and you're short on time, you can merge before they finish.
2. Select **Merge pull request** > **Confirm merge**.
3. Update `main` in your environment, or ask Copilot to do it:

   ```bash
   git checkout main
   git pull --ff-only
   ```

## Done when

- Asset cards show the location, the checks pass and your PR is merged.
- You've rewritten at least two of the makeover prompts.

## Extra challenges

Ahead of the agenda? Try these:

- Before you merge, run `/review` (CLI or app) or request **Copilot** as a reviewer on the PR.
- Ask Copilot to explain the diff as if it were reviewing a colleague's PR.
- Send your rewritten fault-report-form prompt and check the findings against `.github/instructions/ui.instructions.md` yourself. Which one would you fix first?

[Next: Lab 3, Plan and decompose →](3-plan-and-decompose.md)
