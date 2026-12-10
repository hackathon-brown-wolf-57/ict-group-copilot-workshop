# Facilitator guide

ICT Group Dev AI Day · Friday 11 December 2026 · Organization: [hackathon-brown-wolf-57](https://github.com/hackathon-brown-wolf-57)

## Repositories

| Repository | Purpose |
|---|---|
| [ict-group-copilot-workshop](https://github.com/hackathon-brown-wolf-57/ict-group-copilot-workshop) | Workshop instructions (this repository) |
| [caldova-careers](https://github.com/hackathon-brown-wolf-57/caldova-careers) | Template repository that participants copy |
| [caldova-natethebuilder](https://github.com/hackathon-brown-wolf-57/caldova-natethebuilder) | Facilitator demo repository, created from the template |

> [!IMPORTANT]
> Don't put the sign-up link in any repository: the organization's repositories are public. Share it on a slide or in the chat.

## Organization checklist

Check these in the organization settings before participants arrive.

- [ ] **Copilot seats:** participants get a seat when they join through the sign-up link. Test with a second account and check <https://github.com/settings/copilot>.
- [ ] **Copilot policies:** Copilot CLI, Copilot Chat in the IDE and Copilot Chat on github.com are enabled. Also enable **MCP servers in Copilot** (Labs 1 and 6) and, optionally, **Copilot code review** (Lab 7) and **Copilot cloud agent** (stretch exercises).
- [ ] **Codespaces:** to have the organization pay for codespaces, enable Codespaces for all members with organization ownership and set a Codespaces budget. Otherwise participants can still create codespaces on these public repositories, billed to their personal account's free monthly usage.
- [ ] **Actions:** allowed for the organization's repositories, including `actions/checkout`, `actions/setup-node` and `actions/upload-artifact`. The template's bootstrap workflow creates the 9 issues in each new repository.
- [ ] **Repository creation:** members can create public repositories.

## Run of show

| Time | Block | Notes |
|---|---|---|
| 0:00–0:30 | Presentation | Show the sign-up link and the template link early. Ask participants to join, create their repository and start a codespace while you talk. |
| 0:30–0:45 | Labs 0 and 1 | Demo Copilot CLI in a codespace. Help anyone without a seat or issues. |
| 0:45–1:05 | Lab 2 | Show the vague and the specific prompt side by side. |
| 1:05–1:35 | Lab 3 | Stress the decomposition prompt and answering the plan questions. Autopilot takes several minutes. |
| 1:35–1:45 | Break | Autopilot runs can continue during the break. |
| 1:45–2:00 | Lab 4 | Instructions change behavior without changing the prompt. |
| 2:00–2:20 | Lab 5 | Part B, the add-job-posting skill, is new compared with the original lab. |
| 2:20–2:40 | Lab 6 | Playwright MCP needs Chromium, which the codespace installs. |
| 2:40–2:50 | Lab 7 | Merge with `/pr agentmerge`, `/pr-merge` or on GitHub. |
| 2:50–3:00 | Wrap-up | Team playbook and Q&A. Remind participants to fork their repositories. |

If you're running late, skip step 2 of Lab 6 and leave Lab 8 as homework.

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
- To keep the workshop, copy `ict-group-copilot-workshop` and `caldova-careers` to a persistent account or organization before then.
