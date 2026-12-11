# Lab 4: Custom instructions

**Time:** 1:50–2:05 · [← Lab 3](3-plan-and-decompose.md) · [Overview](../README.md) · [Lab 5 →](5-skills.md)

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
   Which instruction files apply when you edit src/lib/assets.ts, and which apply when you edit e2e-tests/home.spec.ts? Don't change anything.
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

## 3. Add a path-specific instruction file

Path-specific instructions load only when Copilot works on matching files, so they can be detailed without crowding every request.

1. Create `.github/instructions/accessibility.instructions.md` with this content and save it:

   ```markdown
   ---
   description: 'Accessibility rules for Caldova Infra pages and components'
   applyTo: '**/*.astro'
   ---

   # Accessibility rules

   - Every search, filter, sort or form control has a visible label that is connected to the control.
   - When a search, filter or sort changes the asset list, announce the number of matching assets in an `aria-live="polite"` region.
- Never show status with colour alone: every status tag also has a text label.
   - Every control works with the keyboard alone, and the focus indicator stays visible.
   - Empty states explain why nothing is shown and offer a way to reset.
   ```

2. In the same conversation, send:

   ```plaintext
   Review the filter controls you built against the instruction files that apply to them, including the new accessibility instructions. Fix any gaps, update the tests to cover them, and run the relevant checks.
   ```

3. Review the changes. Did Copilot add a live region for the number of matching assets? Did it change only what the rules required?

## 4. Back at work

To create instructions for your own repositories:

- **CLI or app:** run `/init` in a repository to generate a starting `.github/copilot-instructions.md`.
- **VS Code:** run **Chat: Open Customizations** from the Command Palette and create a file on the **Instructions** tab, for the workspace or for yourself.

Keep them short and specific: how to build and test, conventions that aren't obvious from the code, and anything the agent must never do.

## Done when

- The filtering code has TSDoc comments and the checks still pass.
- Your accessibility instructions exist and the filter controls follow them.

## Extra challenges

Ahead of the agenda? Try these:

- Ask Copilot to draft one more path-specific instruction file based on patterns it sees in `src/components/`, then review the draft before you keep it.
- Ask `Which instruction files did you use for your last change, and which rule changed the result most?`
- Draft the five instructions you'd add to your own team's main repository: how to build and test, the conventions new colleagues always miss, and what the agent must never do. Keep the draft outside this public repository.
- Work on PLC code? Instructions work for any language. Write instructions for Structured Text in the [industrial level of Lab 8](8-challenge-round.md#industrial-level-lock-gate-traceability-45-minutes-or-more).

[Next: Lab 5, Skills →](5-skills.md)
