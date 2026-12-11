# Lab 0: Join and set up

**Time:** 0:30–0:40, but start during the presentation · [Overview](../README.md) · [Next: Lab 1 →](1-meet-your-agent.md)

## Goal

Join the workshop organization, create your own copy of Caldova Infra, and open it in your chosen surface.

## 1. Join the organization

1. Open the sign-up link your facilitator shares and sign in with your **personal** GitHub account.
2. Accept the invitation to the **hackathon-brown-wolf-57** organization. If you don't see it, check your email or open <https://github.com/orgs/hackathon-brown-wolf-57/invitation>.
3. Open <https://github.com/settings/copilot> and check that you have Copilot through the organization. It can take a few minutes after you join.

> [!NOTE]
> - Read the terms on the sign-up page before you join. If you pay for Copilot Pro or Pro+ yourself, that subscription is affected when an organization seat is assigned.
> - If you already get Copilot through another organization, set **Usage billed to** on <https://github.com/settings/copilot> to the workshop entry (**MSFT/GH Hackathons**).

## 2. Create your repository from the template

1. Open <https://github.com/hackathon-brown-wolf-57/caldova-infra>.
2. Select **Use this template** > **Create a new repository**.
3. Fill in:
   - **Owner:** `hackathon-brown-wolf-57`
   - **Repository name:** `caldova-infra-<your-github-handle>`, for example `caldova-infra-octocat`
   - **Visibility:** Public
4. Select **Create repository**.
5. Open the **Issues** tab. Within about a minute a workflow creates **11 issues**, then removes itself in a cleanup commit. Refresh until they appear.

> [!TIP]
> No issues after two minutes? Open **Actions** > **Bootstrap issues** > **Run workflow**.

## 3. Open your environment

<details open>
<summary><strong>Codespace with Copilot CLI or VS Code (recommended)</strong></summary>

1. In your new repository, select **Code** > **Codespaces** > **Create codespace on main**.
2. Wait while the codespace builds. Setup installs the dependencies and Playwright Chromium and prepares the database, which takes a few minutes. Copilot CLI and the Copilot Chat extension are preinstalled.
3. If VS Code asks whether you trust the authors of the files in this folder, select **Yes, I trust the authors**.
4. When setup has finished, run these commands in the terminal. `git pull` picks up the cleanup commit if your codespace started before the workflow finished.

   ```bash
   git pull --ff-only
   npm run dev
   ```

5. Open forwarded port **4321**: select **Open in Browser** in the notification, or use the **Ports** panel. Check that Caldova Infra lists **14 assets**, and open one to see its detail page and the fault report form.
6. Back in the terminal, stop the server with <kbd>Ctrl</kbd>+<kbd>C</kbd>.

To use VS Code desktop instead of the browser, open the Command Palette in the codespace and run **Codespaces: Open in VS Code Desktop**.

</details>

<details>
<summary><strong>GitHub Copilot app on your laptop</strong></summary>

You need Git, Node.js 24 or later, and the GitHub Copilot app from <https://github.com/features/ai/github-app>. Sign in with the same personal GitHub account.

1. In the app, select **+** next to **Sessions**, then **Add GitHub repository** (or **Clone**), and choose `hackathon-brown-wolf-57/caldova-infra-<your-github-handle>`.
2. Start a session on the repository with environment **This computer** and workspace **Current checkout**. A new worktree would need its own dependency install.
3. Ask Copilot to prepare the project:

   ```plaintext
   Install the dependencies with npm ci, install Playwright Chromium with npx playwright install chromium, and run npm run db:setup. Tell me if anything fails.
   ```

4. Ask Copilot to start the app, open <http://localhost:4321> and check that 14 assets are listed. Then ask it to stop the server.

</details>

### Optional: connect the GitHub Copilot app to a codespace (preview)

The template includes a second dev container configuration, `.devcontainer/copilot-app-host/devcontainer.json`. It adds the Copilot host service so the GitHub Copilot app can run sessions inside a codespace. This is a preview and may not be available for your account.

1. In your repository, select **Code** > **Codespaces** > **…** > **New with options**.
2. Under **Dev container configuration**, choose **Caldova Infra (Copilot app host, preview)** and create the codespace.
3. In the GitHub Copilot app, choose the codespace as the environment when you start a session.

If it doesn't appear, use the app on your laptop or a codespace with the CLI or VS Code instead.

## Done when

- You're a member of the organization and Copilot is active for your account.
- Your `caldova-infra-<your-github-handle>` repository has 11 issues.
- The app runs and lists 14 assets.

[Next: Lab 1, Meet your agent →](1-meet-your-agent.md)
