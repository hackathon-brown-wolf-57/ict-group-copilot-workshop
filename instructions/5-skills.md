# Lab 5: Skills

**Time:** 2:05–2:25 · [← Lab 4](4-custom-instructions.md) · [Overview](../README.md) · [Lab 6 →](6-agents-and-mcp.md)

## Goal

Use an existing skill, improve it, then create your own skill for a repeatable task.

## What is a skill?

A skill is a folder with a `SKILL.md` file (a name, a description and instructions) plus any supporting files, such as templates or scripts. Copilot reads the descriptions and loads a skill only when your request matches, so a repeatable workflow becomes a one-line prompt. Repository skills live in `.github/skills/` and are shared through Git; personal skills live in `~/.copilot/skills/`. Skills follow the open [Agent Skills specification](https://agentskills.io/specification), so the same skill works in Copilot CLI, VS Code and the GitHub Copilot app.

## Part A: Improve an existing skill (10 minutes)

1. Open `.github/skills/quality-checks/SKILL.md` and read it. It runs lint, type checking and unit tests.
2. Send:

   ```plaintext
   Run the tests and linters.
   ```

   Notice that Copilot uses the quality-checks skill, and note how it reports the results.

3. Add this section to the end of `SKILL.md` and save:

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

4. Reload the skill. In the **CLI or app**, enter `/skills reload`. **VS Code** picks up the change automatically; you can check the skill under **Chat: Open Customizations** > **Skills**.
5. Send `Run the tests and linters.` again and compare the report.

## Part B: Create your own skill (10 minutes)

Adding a monitored asset is a typical repeatable task: there's a schema, a house style and tests that depend on the asset list. Let Copilot write the skill.

1. Send:

   ```plaintext
   Create a skill in .github/skills/add-asset/ with a SKILL.md and a template.md for adding a new monitored asset to Caldova Infra. The skill should:
   - follow the asset schema in src/content.config.ts and use existing assets in src/content/assets/ as the style reference, including the body sections
   - only use asset types and statuses that already exist in src/types/asset.ts
   - use a kebab-case file name, because the file name becomes the URL slug and the asset ID on fault reports
   - ask me for any missing details, such as availability, commissioning year, last inspection date and summary, instead of inventing them
   - never add assets to the database or its migrations, because assets live in Markdown
   - check tests for hard-coded asset counts or names that the new asset changes
   - finish by running the quality-checks skill
   Just create the skill for now so I can review it.
   ```

2. Review `SKILL.md`. Is the `description` specific enough that Copilot will choose the skill for the right requests, and only those? Ask for changes if not.
3. Reload skills. In the **CLI or app**, enter `/skills reload`.
4. Use it:

   ```plaintext
   Add a vital pumping station named Houten Zuid Pumping Station in Houten, Utrecht. It's operational.
   ```

5. Check that Copilot used your skill and asked for the details you left out instead of inventing them. Answer its questions, for example 99.5% availability, commissioned in 2008 and last inspected on 2 December 2026. Then check that it created `src/content/assets/houten-zuid-pumping-station.md` and ran the quality checks.
6. Start the app and open the new asset's card and detail page. Filter by **Pumping station**: you should now see 4.

> [!TIP]
> Any workflow you explain to a colleague more than twice is a candidate for a skill: release notes, adding an API endpoint, a review checklist, or turning requirements into FAT test cases.

## Done when

- The quality-checks skill reports results in the new format.
- Your add-asset skill exists and added Houten Zuid Pumping Station.

## Extra challenges

Ahead of the agenda? Try these:

- Ask Copilot to add a short checklist to your skill for reviewing a new asset before it's published, for example that a vital asset's maintenance notes name its change and test procedure.
- Create a `release-notes` skill that writes release notes from the pull requests merged into `main`, grouped into features, fixes and documentation, in plain language for non-developers. Try it in [Lab 7](7-ship-it-and-wrap-up.md) after you merge.
- Write a skill for your own team's workflow, such as `plc-code-review`, which reviews Structured Text against your naming conventions and requirements, or `fat-test-cases`, which drafts FAT test cases from a requirements document. The [stack starters](../stack-starters.md) have prompts to start from. Don't use company code or data: this repository is public.
- Browse community skills in [github/awesome-copilot](https://github.com/github/awesome-copilot/tree/main/skills) and pick one that would help your team.

[Next: Lab 6, MCP and a custom QA agent →](6-agents-and-mcp.md)
