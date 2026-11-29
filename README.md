# Godot Boilerplate

Starter template for creating new Godot 4.7 projects with GECS, GUT, and the Godot MCP Toolkit. Architecture rules for developers and agents are documented in `AGENTS.md`.

## Getting Started

From the project root, install the pinned engine version, sync the addons, and open the editor:

```powershell
gdenv godot install 4.7.2-stable
gdenv sync -y
gdenv editor
```

Run the project with `gdenv run`. Test instructions are documented in `AGENTS.md`. Connecting an MCP client to the editor requires Node.js 22 or later.

After copying the template into a new project, change `config/name` in `project.godot` and add your own scenes, resources, and ECS code. Do not update engine or addon versions without an agreed change to `gdenv.toml`.