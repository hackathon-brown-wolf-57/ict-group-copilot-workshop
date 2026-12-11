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

Adding a job posting is a typical repeatable task: there's a schema, a house style and tests that count roles. Let Copilot write the skill.

1. Send:

   ```plaintext
   Create a skill in .github/skills/add-job-posting/ with a SKILL.md and a template.md for adding a new job posting to this site. The skill should:
   - follow the job schema in src/content.config.ts and use existing postings in src/content/jobs/ as the style reference
   - reuse existing departments where possible and use a kebab-case file name, because the file name becomes the URL slug
   - ask me for any missing details instead of inventing them
   - never add jobs to the database or seed scripts
   - check tests for hard-coded role counts that the new posting changes
   - finish by running the quality-checks skill
   Just create the skill for now so I can review it.
   ```

2. Review `SKILL.md`. Is the `description` specific enough that Copilot will choose the skill for the right requests, and only those? Ask for changes if not.
3. Reload skills. In the **CLI or app**, enter `/skills reload`.
4. Use it:

   ```plaintext
   Add a full-time Platform Engineer role in the Technology department, based in Utrecht, Netherlands.
   ```

5. Check that Copilot used your skill, asked for any missing details, created a new file in `src/content/jobs/` and ran the quality checks. Start the app and confirm that **Utrecht** now appears in your location filter.

> [!TIP]
> Any workflow you explain to a colleague more than twice is a candidate for a skill: release notes, adding an API endpoint, a migration checklist or a review checklist.

## Done when

- The quality-checks skill reports results in the new format.
- Your add-job-posting skill exists and added the Utrecht role.

## Extra challenges

Ahead of the agenda? Try these:

- Ask Copilot to add a short checklist to your skill for reviewing a new posting before it's published.
- Create a `release-notes` skill that writes release notes from the pull requests merged into `main`, grouped into features, fixes and documentation, in plain language for non-developers. Try it in [Lab 7](7-ship-it-and-wrap-up.md) after you merge.
- Browse community skills in [github/awesome-copilot](https://github.com/github/awesome-copilot/tree/main/skills) and pick one that would help your team.

[Next: Lab 6, MCP and a custom QA agent →](6-agents-and-mcp.md)
