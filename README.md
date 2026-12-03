# AlexElizard's dotfiles

Managed with [mise](https://mise.jdx.dev): [bootstrap](https://mise.jdx.dev/bootstrap.html)
installs packages and development tools, while [dotfiles](https://mise.jdx.dev/dotfiles.html)
deploys application configs. These dotfiles target Fedora Workstation.

## Install

1. Install mise **2026.12.0 or newer** with the [official installer](https://mise.jdx.dev/installing-mise.html):
   ```shell
   curl -fsSL https://mise.run | sh
   ```
2. Clone this repo to `~/.dotfiles`:
   ```shell
   git clone git@github.com:AlexElizard/dotfiles.git ~/.dotfiles
   ```
3. Bootstrap using the repository config. The absolute path to `mise` makes the command
   work before shell activation is deployed:
   ```shell
   MISE_CONFIG_FILE="$HOME/.dotfiles/.config/mise/config.toml" ~/.local/bin/mise bootstrap
   ```

## Update

```shell
MISE_CONFIG_FILE="$HOME/.dotfiles/.config/mise/config.toml" ~/.local/bin/mise bootstrap
```

## Zed: one feature, two main threads

Plan Mode is a custom workflow, not a built-in Zed mode. It adapts [williandrade’s planning workflow](https://github.com/zed-industries/zed/discussions/34436#discussioncomment-16799275) into a restricted profile and an explicitly invoked skill. Bootstrap deploys the [profiles](.config/zed/settings.json), [personal instructions](.config/zed/AGENTS.md), and [plan-mode skill](.agents/skills/plan-mode/SKILL.md) as copies. No external skills are required. If migrating an existing home directory, check `~/.agents/skills/` for leftover copies of `codebase-design`, `grilling`, and `system-design`.

1. Open the **target project** in native Zed Agent. In a new thread select **Plan Mode**, check **GPT-6.2-Astra / High**, type `/` and select **plan-mode**. Describe the desired behavior and how you would recognize success. The profile does not activate the skill on its own. Scouts return evidence to this thread; only the parent writes the plan.
2. Open the linked `.zed/plans/*.plan.md`. Review the decisions, acceptance criteria and checks. Make corrections in the same file or the same Plan Mode thread. When satisfied, set `Status: approved` yourself and save.
3. Start **one clean Write thread** in that project, check **GPT-6.2-Sol / High**, and attach the approved file using `@`. Send: “Implement the attached approved plan. Start with the first unchecked item; mark each item only after its check passes. Run Zed diagnostics and the project tests before reporting completion.” Resume this thread after interruptions; the file records progress, not the chat summary.

The top-level `context_servers` in `.config/zed/settings.json` keeps `context7`, `mise`, and `playwright` enabled (`"enabled": true`).
Write exposes all three immediately (`"enable_all_context_servers": true`). Plan Mode uses `"enable_all_context_servers": false` and allows only `context7`.
In Plan Mode, `terminal`, delete, and move tools are unavailable; the one-plan write boundary is a skill instruction, **not** a filesystem ACL.

## Layout

| File                             | Purpose                                                   |
| -------------------------------- | --------------------------------------------------------- |
| `.config/mise/config.toml`       | Fedora packages, development tools, hooks, and dotfiles   |
| `.config/mise/miserc.toml`       | Global mise settings, deployed with the rest of `.config` |
| `.config/mise/tasks`             | Custom mise tasks                                         |
| `.config/{ghostty,git,ruff,zed}` | Application configs, deployed as copies                   |

Ghostty starts Fish via `command = /usr/bin/fish`, independently of the account's
login shell. Bash can remain the login shell; no `chsh` or automatic Fish launch
from `.bashrc` is needed.
