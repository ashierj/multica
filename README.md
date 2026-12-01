<div align="center">

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/logo-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.gif">
  <img alt="Multica" src="docs/assets/logo-light.gif" width="240">
</picture>

**A source-available workspace for teams working with AI coding agents.**

Assign an issue to a teammate or an agent. Agents run tools like Claude Code, Codex,
and Cursor on computers you connect, then post progress and results back to the issue for review.

[Quickstart](https://multica.ai/docs/cloud-quickstart) · [Download Desktop](https://multica.ai/download) · [Self-host](SELF_HOSTING.md) · [Docs](https://multica.ai/docs) · [Discord](https://discord.gg/W8gYBn226t)

[![CI](https://github.com/multica-ai/multica/actions/workflows/ci.yml/badge.svg)](https://github.com/multica-ai/multica/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/multica-ai/multica?style=flat)](https://github.com/multica-ai/multica/releases)

**English | [简体中文](README.zh.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md)**

</div>

<p align="center">
  <img src="apps/docs/public/images/docs/workspace-overview.webp" alt="Multica issue board showing work assigned to people and agents" width="100%">
</p>

## Get started

- **Cloud** — sign in at [multica.ai](https://multica.ai) and connect a computer to run agents.
- **Desktop** — [download the app](https://multica.ai/download) for macOS, Windows, or Linux.
  After you sign in, Desktop registers this computer as a runtime. It can connect to
  [Multica Cloud or a self-hosted server](https://multica.ai/docs/desktop-app#connecting-to-a-self-hosted-instance).
- **Self-host** — [deploy the server](SELF_HOSTING.md) on your own infrastructure with
  Docker Compose or Helm, then connect the computers that will run agents.

### Run your first agent

1. **Connect a runtime.** Install and sign in to a [supported AI coding tool](https://multica.ai/docs/install-agent-runtime)
   on the computer where the agent will run. Desktop detects tools on the current computer. To connect
   from the web or add a different machine, open **AI Team → Runtimes → Add → Other machine or server**
   and follow the commands shown there.
2. **Create an agent.** Open **AI Team → Agents → New agent**, choose the runtime and an AI coding tool,
   and give the agent a name.
3. **Assign an issue and review the result.** Assign a new or existing issue to the agent and open it
   to follow the run in the execution log. Progress and results appear in the issue timeline.

[Cloud quickstart](https://multica.ai/docs/cloud-quickstart) · [Self-host quickstart](https://multica.ai/docs/self-host-quickstart) · [Troubleshooting](https://multica.ai/docs/troubleshooting)

## How it works

The issue holds the description, discussion, and assignee. Multica queues a run when an agent
starts work. The runtime on a connected computer claims the run, invokes the configured coding
tool, and reports back to the issue. Review the result alongside the original request and,
when the agent opens one, its linked pull request.

| I want to… | Start here |
| --- | --- |
| Share agents across a team | [Team agent pool](https://multica.ai/docs/team-agent-pool) · [Squads](https://multica.ai/docs/squads) · [Agent permissions](https://multica.ai/docs/agents#permissions-and-access) |
| Give agents the context they need | [Projects](https://multica.ai/docs/projects) · [Skills](https://multica.ai/docs/skills) |
| Start work or automate recurring tasks | [Assigning issues](https://multica.ai/docs/assigning-issues) · [Mentions and chat](https://multica.ai/docs/triggering-agents) · [Autopilots](https://multica.ai/docs/autopilots) |
| Inspect a run or coordinate a handoff | [Runs](https://multica.ai/docs/tasks) · [Project workflows](https://multica.ai/docs/workflows) |
| Connect Git or chat | [GitHub](https://multica.ai/docs/github-integration) · [GitLab, Gitea, and Forgejo](https://multica.ai/docs/vcs-integration) · [Chat channels](https://multica.ai/docs/channels) |
| Run or administer Multica | [Daemon and runtimes](https://multica.ai/docs/daemon-runtimes) · [Security model](https://multica.ai/docs/security-model) · [CLI and API](https://multica.ai/docs/cli) |
| Use the workspace on iOS | [Build the mobile app from source](https://multica.ai/docs/mobile-app) |
| Compare Multica with other tools | [Linear and Jira](https://multica.ai/docs/compare/linear-jira) · [OpenHands, Devin, and Factory](https://multica.ai/docs/compare/openhands-devin-factory) · [Worktree managers](https://multica.ai/docs/compare/worktree-managers) |

See [How Multica works](https://multica.ai/docs/how-multica-works) for which data is stored on the
server and what runs on connected computers. Self-hosted deployment telemetry and the opt-out
setting are documented in the [Self-Hosting Guide](SELF_HOSTING.md#anonymous-deployment-telemetry).

## Supported agent CLIs

One workspace can use multiple coding tools, including Claude Code, Codex, Cursor Agent,
GitHub Copilot CLI, OpenCode, and Kimi. The runtime uses the tool and account configured on
its computer. See the [full provider list and capabilities](https://multica.ai/docs/providers)
and [installation instructions](https://multica.ai/docs/install-agent-runtime).

## Development

Install the prerequisites listed in the [Contributing Guide](CONTRIBUTING.md#prerequisites),
then run:

```bash
make dev
```

This prepares the checkout and local database, then starts the API and web app in the foreground.
The command prints their URLs. Press `Ctrl+C` to stop both services. See the
[Contributing Guide](CONTRIBUTING.md) for worktrees, managed environments, and testing.

### Repository layout

| Path | What lives here |
| --- | --- |
| [`apps/web/`](apps/web/) and [`apps/desktop/`](apps/desktop/) | Next.js web app and Electron desktop app |
| [`apps/mobile/`](apps/mobile/) | Expo and React Native client for iPhone and iPad |
| [`apps/docs/`](apps/docs/) | Documentation site |
| [`packages/`](packages/) | Shared logic, UI, and views |
| [`server/`](server/) | Go backend, PostgreSQL schema, CLI, and agent daemon |

Read the [CLI and daemon guide](CLI_AND_DAEMON.md) for runtime internals and [VISION.md](VISION.md)
for the project's name and direction.

## License

Multica is distributed under the [Multica License](LICENSE), which includes Apache License 2.0
and additional conditions on third-party hosting, commercial embedding, and branding. The
license permits self-hosting for internal use within a single organization and excludes the
enterprise directories. Attribution notices are in [NOTICE](NOTICE).
