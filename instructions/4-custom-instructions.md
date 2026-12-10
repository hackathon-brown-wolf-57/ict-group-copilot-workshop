# Lab 4: Custom instructions

**Time:** 1:45–2:00 · [← Lab 3](3-plan-and-decompose.md) · [Overview](../README.md) · [Lab 5 →](5-skills.md)

## Goal

See how repository instructions shape Copilot's work, then change a coding standard and have Copilot apply it.

## How instructions work

- **`.github/copilot-instructions.md`** applies to every request in the repository: architecture, conventions and how to run checks.
- **`.github/instructions/*.instructions.md`** apply when Copilot works on files that match their `applyTo` pattern.
- **`AGENTS.md`** files are also read by Copilot.
- **Personal instructions** apply to all your own repositories. Repository instructions are shared with your team through Git, which is what makes them powerful.

## 1. Explore

1. Open `.github/copilot-instructions.md` and skim it.
2. Look at the `applyTo` line at the top of each file in `.github/instructions/`:

   | File | `applyTo` |
   |---|---|
   | `astro.instructions.md` | `**/*.astro` |
   | `content.instructions.md` | `src/content.config.ts,src/lib/*.ts,src/types/*.ts` |
   | `drizzle.instructions.md` | `db/**/*.ts,src/lib/*.ts` |
   | `playwright.instructions.md` | `**/*.spec.ts` |
   | `style.instructions.md` | `**/*.{astro,css}` |
   | `unit-tests.instructions.md` | `**/*.test.ts` |
   | `ui.instructions.md` | None. Mention it in your prompt when you want it used. |

3. In your Lab 3 conversation, ask:

   ```plaintext
   Which instruction files apply when you edit src/lib/jobs.ts, and which apply when you edit e2e-tests/home.spec.ts? Don't change anything.
   ```

## 2. Change a coding standard

1. Open `.github/copilot-instructions.md`. Under `## Code standards`, add this bullet and save:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

2. In the same conversation, send:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

3. Review the changes. Do the new TSDoc comments explain the filtering code accurately?

> [!TIP]
> In VS Code, expand the references at the top of a response to see which instruction files were used. In the CLI or the app, ask Copilot which instruction files it used.

## 3. Back at work

To create instructions for your own repositories:

- **CLI or app:** run `/init` in a repository to generate a starting `.github/copilot-instructions.md`.
- **VS Code:** run **Chat: Open Customizations** from the Command Palette and create a file on the **Instructions** tab, for the workspace or for yourself.

Keep them short and specific: how to build and test, conventions that aren't obvious from the code, and anything the agent must never do.

## Done when

- The filtering code has TSDoc comments and the checks still pass.

## Finish early?

Ask Copilot to draft one more path-specific instruction file based on patterns it sees in `src/components/`, then review the draft before you keep it.

[Next: Lab 5, Skills →](5-skills.md)
