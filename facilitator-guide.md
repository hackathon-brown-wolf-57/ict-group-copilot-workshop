# Facilitator guide

ICT Group Dev AI Day · Friday 11 December 2026 · Organization: [hackathon-brown-wolf-57](https://github.com/hackathon-brown-wolf-57)

## Repositories

| Repository | Purpose |
|---|---|
| [ict-group-copilot-workshop](https://github.com/hackathon-brown-wolf-57/ict-group-copilot-workshop) | Workshop instructions (this repository) |
| [caldova-infra](https://github.com/hackathon-brown-wolf-57/caldova-infra) | Template repository that participants copy: the Caldova Infra app and the industrial lock-gate track |
| [caldova-infra-natethebuilder](https://github.com/hackathon-brown-wolf-57/caldova-infra-natethebuilder) | Facilitator demo repository, created from the template |

> [!IMPORTANT]
> Don't put the sign-up link in any repository: the organization's repositories are public. Share it on a slide or in the chat.

## Know the room

ICT Group builds industrial software for clients in vital infrastructure, public mobility, high tech, automotive and logistics, so expect PLC and SCADA engineers, test engineers, and .NET, Java and embedded developers.

- The core path uses a web app because it runs, tests and previews anywhere. Say early that the habits transfer to any language, and show the `industrial/lock-gate/` folder.
- Point PLC, SCADA and test engineers to the [industrial level](instructions/8-challenge-round.md#industrial-level-lock-gate-traceability-45-minutes-or-more) of Lab 8 once they've done Lab 4, or straight after Lab 2 if they prefer it to the web app.
- Work through the industrial level yourself before the session, so you can coach people through checking the traceability matrix against the code.
- Share the [stack starters](stack-starters.md) in the wrap-up, and remind people not to put client code or data in this public organization.

## Organization checklist

Check these in the organization settings before participants arrive.

- [ ] **Copilot seats:** participants get a seat when they join through the sign-up link. Test with a second account and check <https://github.com/settings/copilot>.
- [ ] **Copilot policies:** Copilot CLI, Copilot Chat in the IDE and Copilot Chat on github.com are enabled. Also enable **MCP servers in Copilot** (Labs 1 and 6) and, optionally, **Copilot code review** (Lab 7) and **Copilot cloud agent** (Lab 8).
- [ ] **Codespaces:** to have the organization pay for codespaces, enable Codespaces for all members with organization ownership and set a Codespaces budget. Otherwise participants can still create codespaces on these public repositories, billed to their personal account's free monthly usage.
- [ ] **Actions:** allowed for the organization's repositories, including `actions/checkout`, `actions/setup-node` and `actions/upload-artifact`. The template's bootstrap workflow creates the 11 issues in each new repository.
- [ ] **Repository creation:** members can create public repositories.

## Run of show

| Time | Block | Notes |
|---|---|---|
| 0:00–0:30 | Presentation | Show the sign-up link and the template link early. Ask participants to join, create their repository and start a codespace while you talk. |
| 0:30–0:45 | Labs 0 and 1 | Demo Copilot CLI in a codespace. Help anyone without a seat or issues. |
| 0:45–1:10 | Lab 2 | Show the vague and the specific prompt side by side. Participants do the prompt makeover while their PR checks run. |
| 1:10–1:40 | Lab 3 | Stress the decomposition prompt and answering the plan questions. Autopilot takes several minutes. |
| 1:40–1:50 | Break | Autopilot runs can continue during the break. |
| 1:50–2:05 | Lab 4 | Instructions change behavior without changing the prompt. The accessibility file shows path-specific instructions at work. |
| 2:05–2:25 | Lab 5 | Part B, the add-asset skill, is new compared with the original lab. Check that the skill asks for missing details instead of inventing them. |
| 2:25–2:45 | Lab 6 | Playwright MCP needs Chromium, which the codespace installs. Step 5 is the iterate loop: fix one thing, verify, repeat. |
| 2:45–2:55 | Lab 7 | Merge with `/pr agentmerge`, `/pr-merge` or on GitHub. |
| 2:55–3:00 | Wrap-up | Team playbook, stack starters and Q&A. Remind participants to fork their repositories. |

## Pacing

The core path fills the agenda for most participants. Every lab ends with **Extra challenges**, and [Lab 8: Challenge round](instructions/8-challenge-round.md) has four levels, from a 15-minute single-prompt exercise to open-ended work, plus an industrial level of 45 minutes or more, so fast participants don't run out of work.

| Checkpoint | Most participants should have | If the room is behind |
|---|---|---|
| 1:10 | Merged the Lab 2 PR | Skip the prompt makeover and merge before the checks finish. |
| 1:40 | Filtering working in the browser | Let autopilot finish during the break. |
| 2:25 | Accessibility instructions applied and the add-asset skill created | Skip Part A of Lab 5. |
| 2:45 | A QA report and one fix | Skip step 2 and step 5 of Lab 6. |

If the room is ahead, point people to the extra challenges and then to Lab 8.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Copilot says the account has no access | Check <https://github.com/settings/copilot>. The seat can take a few minutes after joining. If they have Copilot through another organization, set **Usage billed to** to the workshop entry. |
| Can't join the organization | Enterprise Managed User accounts can't join; use a personal account. |
| No issues in a new repository | **Actions** > **Bootstrap issues** > **Run workflow**. If there are no runs at all, check that Actions are allowed. |
| Codespace setup failed | Open the creation log (**Codespaces: View Creation Log**), then run `npm ci && npx playwright install --with-deps chromium && npm run db:setup`. |
| `copilot: command not found` | `npm install -g @github/copilot` |
| Copilot CLI isn't signed in | `/login` |
| Copilot CLI closed by accident | `copilot --resume --yolo --enable-all-github-mcp-tools`, then pick the conversation. |
| Port 4321 already in use | Ask Copilot to stop the server it started, or press <kbd>Ctrl</kbd>+<kbd>C</kbd> in the terminal running it. |
| `git pull --ff-only` fails | The bootstrap cleanup commit landed after the participant committed to `main`: run `git pull --rebase`. |
| Playwright MCP fails to start | Check that Chromium is installed with `npx playwright install --with-deps chromium`, and keep `--headless --no-sandbox` in the command. |
| VS Code Chat isn't signed in | Use the Accounts menu (bottom left) to sign in with the same GitHub account. |

## After the event

- The organization and all its repositories are deleted on 14 December 2026 at 00:00 UTC (01:00 CET).
- Remind participants to fork their repositories to their personal accounts.
- To keep the workshop, copy `ict-group-copilot-workshop` and `caldova-infra` to a persistent account or organization before then.
