# Lab 8: Challenge round

**Time:** whenever you're ahead of the agenda, and after the workshop · [← Lab 7](7-ship-it-and-wrap-up.md) · [Overview](../README.md)

## Goal

Put everything together on your own. Your repository has more issues than the core labs use. Pick a level, timebox it, and run the full loop: prompt or plan, build, review, QA and pull request. PLC, SCADA or test engineer? Go straight to the [industrial level](#industrial-level-lock-gate-traceability-45-minutes-or-more).

## Ground rules

- Start every challenge on a new branch from an up-to-date `main`, in a new conversation: `/new` in the CLI, **New Chat** (**+**) in VS Code, a new session in the app.
- Use **Plan** mode for anything that touches more than a couple of files.
- Review every diff, run your QA agent before you open a pull request, and keep each pull request to one issue.
- Count your follow-up prompts. Fewer corrections means a better first prompt or plan.

## Level 1: One precise prompt (about 15 minutes)

**Issue:** Sort assets

Build it with one well-specified prompt in Interactive mode, without plan mode. Use your rewritten sorting prompt from the [Lab 2 prompt makeover](2-prompting-fundamentals.md#8-prompt-makeover-while-the-checks-run), or write a new one with a goal, context, constraints and verification. Sorting must work together with your filters.

**Done when** the checks pass and your PR is merged after no more than two follow-up prompts.

## Level 2: The full loop (about 30 minutes)

**Issue:** Search assets by name, or Paginate assets

1. Reference the issue and plan it in **Plan** mode. Make "How does this work together with the filters?" one of the decisions.
2. Build on autopilot, then review the diff.
3. Run your QA agent against the issue and fix what it finds.
4. Ship it with a pull request.

**Done when** your QA agent reports every acceptance criterion as pass and the PR is merged.

## Level 3: Decompose and run in parallel (45 minutes or more)

**Issue:** Add asset-type pages

1. Break the issue into sub-issues, as in the [Lab 3 extra challenge](3-plan-and-decompose.md#extra-challenges), if you haven't already.
2. Build the independent sub-issues in parallel:
   - **CLI or app:** start your prompt with `/fleet` so Copilot splits the work across subagents that run in parallel, for example `/fleet Implement the sub-issues of "Add asset-type pages" that don't depend on each other.`
   - **CLI:** use `/delegate` to hand one sub-issue to Copilot cloud agent, which works in the background and opens a pull request. This needs the cloud agent to be enabled for the organization.
   - **App:** start a session in the **Cloud** environment for one sub-issue.
   - **VS Code:** work through the sub-issues one conversation at a time.
3. Review and merge the pull requests one at a time.

**Done when** each asset type has its own page and the type tags on cards and detail pages link to it.

## Level 4: Build for your team (open-ended)

**Issue:** Document and apply coding standards, a security review, or your own idea

- Combine instructions and a skill to document the coding standards in this repository and apply them, as the issue asks.
- Create a `security-review` custom agent that checks `src/pages/api/report-fault.ts` and the fault-report validation for input validation, injection and error handling, and reports each finding with a severity, the line and a suggested fix. Secure development is part of IEC 62443-4-1 and NIS2; an agent like this is a first pass that a security specialist still reviews.
- Or build a skill or custom agent for a workflow from your own team, such as pull request descriptions, architecture decision records or a code review checklist, and test it in this repository. Don't use company code or data: this repository is public.

**Done when** a colleague could use your skill or agent without asking you how it works.

## Industrial level: Lock-gate traceability (45 minutes or more)

**Issue:** Trace lock-gate requirements to code and tests

For PLC, SCADA and test engineers, and for anyone curious how an agent copes with code that isn't a web app. The `industrial/lock-gate/` folder holds the Structured Text (IEC 61131-3) controller for the gates of the Lekdijk Lock and its requirements, REQ-LG-001 to REQ-LG-010. Before the next factory acceptance test (FAT), the client wants evidence that every requirement is implemented and tested.

1. **Understand.** In a new conversation, send:

   ```plaintext
   Explain industrial/lock-gate/FB_LockGate.st to a C# developer who has never seen Structured Text: the scan cycle, the state machine, the interlocks and how alarms latch and reset. Cite line numbers. Don't change anything.
   ```

2. **Teach Copilot your conventions.** Ask Copilot to draft `.github/instructions/plc-structured-text.instructions.md` with `applyTo: 'industrial/**/*.st'`, based on the existing code. Review the draft and make sure it covers at least:
   - the naming used in the code: `b` for BOOL, `r` for REAL, `e` for enums, `w` for WORD, `rt` for R_TRIG and `ton` for TON variables, `FB_` and `E_` for function blocks and enums, and UPPER_SNAKE_CASE constants in `VAR CONSTANT`
   - commands from SCADA and the local panel are edge-triggered
   - every change cites the requirement ID it serves, in a comment next to the code
   - never weaken or remove an interlock, and never change behaviour that already meets its requirement

3. **Trace.** Switch to **Plan** mode and send:

   ```plaintext
   Read the issue "Trace lock-gate requirements to code and tests". Plan a traceability matrix in industrial/lock-gate/TRACEABILITY.md that maps every requirement in REQUIREMENTS.md to the lines in FB_LockGate.st that implement it, and marks each one as implemented, partial or missing. For anything not fully implemented, explain the gap and the risk it creates. Cite line numbers for every claim. Don't fix anything yet.
   ```

   Answer its questions, approve the plan and let Copilot create the matrix.

4. **Check the agent's work.** Don't trust the matrix yet. Check every requirement marked partial or missing, and at least two marked implemented, against the code and `REQUIREMENTS.md` yourself. Did Copilot miss a gap, or claim the code does something it doesn't? Ask it to show you the exact lines for anything you doubt.
5. **Specify the tests.** Ask Copilot to write `industrial/lock-gate/FAT-TEST-SPEC.md`, with at least one test case per requirement with preconditions, steps and expected results, following each requirement's verification method. Link each requirement in the matrix to its test case.
6. **Fix after review.** In **Plan** mode, ask for a plan to fix the gaps in `FB_LockGate.st` without changing behaviour that already meets its requirement. Review the plan as you would a colleague's change request, then build it. Run your QA agent against the issue's acceptance criteria, update the matrix, and open a pull request.

> [!IMPORTANT]
> There's no PLC runtime in the codespace, so nothing here is compiled or simulated. Copilot works on plain-text Structured Text, as it would on a real project exported to Structured Text or PLCopen XML. The sample is fictional and not safety-certified. In real projects a qualified engineer reviews every change, and the FAT, not the agent, proves the behaviour.

**Done when** the matrix and the FAT test specification cover all ten requirements, every fix went through a reviewed plan, and your merged PR shows every requirement as implemented and linked to its test case.

## All issues

| Issue | Suggested focus |
|---|---|
| Search assets by name | Level 2: the full loop |
| Sort assets | Level 1: one precise prompt |
| Show availability and asset age on detail pages | Ask before you change: find the detail page first |
| Add asset-type pages | Level 3: decompose and run in parallel |
| Add a network status summary | Reuse the helpers in `src/lib/` |
| Paginate assets | Level 2: make it work together with your filters |
| Filter assets by type and status | The core path, Labs 3 to 7 |
| Document and apply coding standards | Level 4: combine instructions and a skill |
| Add a high-contrast control-room mode | Check contrast and keyboard use with Playwright MCP |
| Add severity to fault reports | Plan mode: it touches the form, the validation and a database migration |
| Trace lock-gate requirements to code and tests | Industrial level |

## Go further

- **`/worktree`** (CLI) creates a separate Git worktree for a task, so two tasks don't touch the same files.
- **Assign an issue to Copilot** on GitHub to have Copilot cloud agent work on it and open a pull request. This also needs the cloud agent to be enabled for the organization.
- **GitHub Copilot app:** sessions in the **Cloud** environment can't preview the site in a browser.
- **Switch surface:** repeat a lab in a different surface and compare the experience.
