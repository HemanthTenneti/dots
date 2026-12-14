# dots

My Linux dotfiles: a Hyprland desktop themed with the [Caelestia](https://github.com/caelestia-dots) shell, plus the terminal tools and AI coding setup I use every day.

## What's inside

| Folder | What it configures |
| --- | --- |
| `caelestia/` | Caelestia shell settings (`shell.json`: bar, launcher, audio, brightness and more) and user overrides for Hyprland |
| `hypr`, `fish`, `foot`, `fastfetch`, `uwsm`, `starship.toml` | Symlinks into Caelestia's own config (`~/.local/share/caelestia/...`), kept here so the whole setup is listed in one place |
| `fuzzel/` | App launcher (JetBrains Mono NF, opens apps in `foot`) |
| `equibop/` | Caelestia theme for Equibop (Discord client) |
| `qtengine/` | Caelestia colour scheme for Qt apps |
| `nvtop/` | GPU monitor colours |
| `xfce4/` | Thunar file manager settings |
| `nvim` | Neovim config, tracked as a submodule pointer |
| `opencode/` | [opencode](https://opencode.ai) AI coding setup (see below) |

## opencode setup

`opencode/` holds a multi-agent workflow for AI-assisted coding:

- **`AGENTS.md`:** the global directive. A planning-only `@personal-assistant` agent breaks work down and hands it to specialist subagents, following a contract-first flow where `@architect` writes the contract before anyone implements it.
- **`agents/`:** the specialists, including architect, backend, frontend (two styles), refiner, shield (security), ops, scout, scribe, professor and a UI cloner.
- **`contract-workflow.md`:** the hand-off workflow in detail.
- **`opencode.json`:** which model each agent runs on, plus MCP servers for Context7 docs and browser automation.
- **`skills/`:** community skill packs for design taste, UI polish and a large library of role-based agents.

## Installing

These are personal configs, so copy what you want rather than installing everything blindly.

```bash
git clone https://github.com/HemanthTenneti/dots.git ~/dots
```

1. Install Hyprland and the [Caelestia](https://github.com/caelestia-dots) shell first. The symlinked folders expect Caelestia's files in `~/.local/share/caelestia/`.
2. Link or copy each folder into `~/.config/`, for example:

   ```bash
   ln -s ~/dots/fuzzel ~/.config/fuzzel
   ln -s ~/dots/caelestia ~/.config/caelestia
   ln -s ~/dots/opencode ~/.config/opencode
   ```

3. For opencode, set `CONTEXT7_API_KEY` in your environment if you want the Context7 MCP server.

Back up your existing configs before linking over them.
