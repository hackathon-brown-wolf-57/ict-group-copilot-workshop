# Coding with agents in GitHub Copilot

**ICT Group · Dev AI Day · Track 1: Fundamentals: prompting, skills, instructions & productivity**

A 3-hour hands-on workshop by Nathan Brahmbhatt, Solution Engineer at Microsoft Netherlands.

You'll work on **Caldova Infra**, the asset-monitoring portal of a fictional operator of tunnels, bridges, locks, pumping stations and a storm-surge barrier in the Netherlands, and take it from GitHub issue to merged pull request with GitHub Copilot as your coding agent. Along the way you'll practise the habits that make agents useful every day: clear prompts, planning and task decomposition, repository instructions, reusable skills, MCP tools and custom agents. The repository also has an **industrial track**: lock-gate control logic in IEC 61131-3 Structured Text, with requirements to trace to code and acceptance tests.

Every lab works in **Copilot CLI**, **VS Code** and the **GitHub Copilot app**, so you can take it straight back to your own workflow.

## What you'll learn

- Write prompts with a clear goal, context, constraints and a way to verify the result.
- Break a feature into small, verifiable steps in plan mode before the agent builds it.
- Work in short loops: review the result, give specific feedback and verify again.
- Make Copilot follow your team's conventions with repository and path-specific instructions.
- Turn repeatable workflows into skills that Copilot loads when they're relevant.
- Extend Copilot with MCP servers and create a custom QA agent.
- Review, ship and merge agent work through pull requests.
- Keep agent work traceable: plans as design records, tests and QA reports as evidence, and a human review before every merge.
- Apply the same workflow to industrial code: explain Structured Text, trace requirements to code and draft factory acceptance tests.

## Agenda

| Time | Block |
|---|---|
| 0:00–0:30 | Presentation: coding with agents in GitHub Copilot. Join the organization and start your codespace during the talk. |
| 0:30–0:45 | [Lab 0: Join and set up](instructions/0-join-and-setup.md) · [Lab 1: Meet your agent](instructions/1-meet-your-agent.md) |
| 0:45–1:10 | [Lab 2: Prompting fundamentals and your first pull request](instructions/2-prompting-fundamentals.md) |
| 1:10–1:40 | [Lab 3: Plan and decompose a feature](instructions/3-plan-and-decompose.md) |
| 1:40–1:50 | Break |
| 1:50–2:05 | [Lab 4: Custom instructions](instructions/4-custom-instructions.md) |
| 2:05–2:25 | [Lab 5: Skills](instructions/5-skills.md) |
| 2:25–2:45 | [Lab 6: MCP and a custom QA agent](instructions/6-agents-and-mcp.md) |
| 2:45–2:55 | [Lab 7: Ship it](instructions/7-ship-it-and-wrap-up.md) |
| 2:55–3:00 | Wrap-up, team playbook and Q&A |

Times are relative to the start of the session. Ahead of the agenda? Every lab ends with extra challenges, and [Lab 8: Challenge round](instructions/8-challenge-round.md) has four levels of practice on the other issues in your repository, plus an [industrial level](instructions/8-challenge-round.md#industrial-level-lock-gate-traceability-45-minutes-or-more) for PLC, SCADA and test engineers. Keep the [cheat sheet](cheatsheet.md) open in a tab, and take the [stack starters](stack-starters.md) back to work: prompts for PLC and SCADA, C# and .NET, Java, C and C++, and Python.

## Before you start

- A **personal** GitHub account on github.com. Enterprise Managed User (EMU) accounts can't join.
- A laptop with a modern browser. To use the GitHub Copilot app on your laptop you also need Git and Node.js 24 or later.
- The **sign-up link** from your facilitator. It adds you to the workshop organization and gives you GitHub Copilot for the event.

> [!IMPORTANT]
> Repositories in the workshop organization are **public**, and the organization is deleted after the event (14 December 2026). Don't add company code, secrets or customer data. To keep your work, fork your repository to your personal account before then.

## Choose your surface

| Surface | Where it runs | Choose it if… |
|---|---|---|
| **Copilot CLI in a codespace** (recommended) | A terminal in a cloud dev environment, in your browser | You want the quickest setup. It matches the facilitator's demo. |
| **VS Code in a codespace** | VS Code in your browser, or VS Code desktop connected to the codespace | You use VS Code every day. |
| **GitHub Copilot app** | The desktop app on your laptop, with a local clone | You want to try the agent-first desktop app. |

Each lab has steps for every surface in expandable sections. Labs 3 to 7 continue one conversation on one branch, so stay on the same surface from Lab 3 until you've shipped in Lab 7.

> [!NOTE]
> The GitHub Copilot app can also run sessions inside a codespace (preview). See the optional step in [Lab 0](instructions/0-join-and-setup.md#optional-connect-the-github-copilot-app-to-a-codespace-preview).

## Repositories

- **This repository** has the workshop instructions. It's kept separate from the app so the instructions don't end up in Copilot's context while you work.
- **[caldova-infra](https://github.com/hackathon-brown-wolf-57/caldova-infra)** is the template for your own app repository. Caldova Infra lets a fictional vital-infrastructure operator monitor its 14 assets and lets anyone report a fault. It's built with Astro, Tailwind CSS, Drizzle ORM with SQLite, Vitest and Playwright, and its `industrial/lock-gate/` folder holds the Structured Text and requirements for the industrial track.

Facilitators: see the [facilitator guide](facilitator-guide.md).

## Credits and licence

Adapted by Nathan Brahmbhatt from [Coding with agents in GitHub Copilot CLI (ILL234)](https://github.com/microsoft/frontiertour27-ILL234-coding-with-agents-in-github-copilot-cli) by [Christopher Harrison](https://github.com/geektrainer), and the [Caldova Careers](https://github.com/github-samples/caldova-careers) sample app, which Caldova Infra is based on. Changes: a 3-hour format, steps for Copilot CLI, VS Code and the GitHub Copilot app, an infrastructure-monitoring app and an industrial PLC track, new prompting, instruction, skill-authoring, QA and traceability exercises, a challenge round, stack starters, and setup for the workshop organization.

Documentation is licensed under [CC BY-SA 4.0](LICENSE-DOCS) and code under the [MIT License](LICENSE). See also [instructions/LICENSE](instructions/LICENSE).

### Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft trademarks or logos is subject to and must follow [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/legal/intellectualproperty/trademarks/usage/general). Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship. Any use of third-party trademarks or logos are subject to those third-party's policies.
