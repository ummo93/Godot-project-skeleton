# AGENTS.md

Mandatory instructions for agents and developers working with this template and projects created from it.

## 1. General Rules

- Before making changes, read this file and review the existing project structure.
- Preserve the architecture defined below; do not introduce alternative layers or parallel code organization patterns without explicit approval.
- `gdenv.toml` is the source of truth for the engine and third-party addon versions. Do not update or replace them without an explicit request.
- Third-party plugins in `addons/` are installed with `gdenv sync -y`. Do not edit their files directly; first look for fixes in project code or settings.
- Preserve the autoload names `ECS` and `MCPRuntimeServer`, as well as the root node `Root`, unless carrying out an explicitly approved architectural change.

## 2. Technical Configuration

- Engine: Godot `4.7.2-stable`; project settings are defined in `project.godot`.
- Renderer: `GL Compatibility`; 3D physics engine: `Jolt Physics`.
- Main scene: `res://root.tscn`, with a root node named `Root` of type `Node3D`.
- ECS: GECS `8.0.0`, autoloaded as `ECS`.
- Testing: GUT `9.7.1`.
- Agent tools: Godot MCP Toolkit `1.1.2`, autoloaded as `MCPRuntimeServer`. The MCP bridge is launched from `.mcp.json` and requires Node.js 22+.

## 3. Application Architecture: GECS

Organize all game and application logic using ECS based on GECS (`res://addons/gecs/`). Scenes define nodes and composition, components store state, and systems implement behavior.

### Components

- Components extend `Component` and contain data only, with no business logic.
- Use the `C_` prefix and strict GDScript typing (for example, `C_Health`, `C_PlayerInput`).
- Every exported property must have a default value.

### Entities

- Entities extend `Entity` and describe game objects through a set of components.
- Keep entity creation and component assembly near the corresponding scene or in dedicated assembly code; do not move system behavior into entities.

### Systems and Observers

- Systems extend `System` and contain logic. Override `query() -> QueryBuilder` and `process(entities: Array[Entity], components: Array, delta: float) -> void` using the GECS query builder.
- Implement reactive handling of component additions, removals, or changes with `Observer`.
- For structural changes to entities or components during iteration, use `cmd` (CommandBuffer) or explicitly account for `safe_iteration`.
- Do not call `ECS.process(delta)` from multiple places: define a single owner of the game loop and use it consistently throughout the project.

### Code Structure

```text
res://
├── root.tscn                 # Main scene; root node Root
├── scenes/                   # Reusable scenes and game screens
├── assets/                   # Models, textures, audio, and other resources
├── scripts/
│   ├── components/           # GECS components (C_*.gd)
│   ├── entities/             # Entities and their component assembly
│   ├── systems/              # GECS systems
│   └── observers/            # GECS observers
├── tests/
│   ├── unit/                 # Unit tests
│   └── integration/          # Integration tests
└── addons/                   # Addons managed by gdenv; do not edit manually
```

Place new code in the appropriate directory. Keep components, system behavior, tests, and third-party addons separate.

## 4. Testing: GUT

- Cover new features and fixes with GUT tests in `res://tests/unit/` or `res://tests/integration/`.
- Test scripts extend `GutTest` and are named `test_<feature>.gd`; test methods use the signature `test_<behavior>() -> void`.
- Isolate test state and free created nodes and resources so tests do not affect one another.
- Test core system logic, component state transitions, observers, and negative scenarios.

Run all tests from the project root:

```powershell
gdenv run -- --headless -s addons/gut/gut_cmdln.gd -gdir=res://tests -ginclude_subdirs -gexit
```

Run a single test file:

```powershell
gdenv run -- --headless -s addons/gut/gut_cmdln.gd -gtest=res://tests/unit/test_example.gd -gexit
```

## 5. MCP Toolkit

- Use the MCP Toolkit to inspect scenes and verify behavior in the editor when it is available.
- Do not use scene or file modification tools without checking the relevant node and context; after making changes, save the scene and verify the result.
- Do not add secrets or tokens to `.mcp.json` or commit them to the repository.

## 6. Pre-Completion Checklist

1. Code follows the ECS layers and directory structure.
2. Relevant GUT tests have been added and run for new logic or fixes.
3. Scene and settings changes have been checked in Godot, if the engine is available.
4. Third-party addons remain unchanged, and dependency versions are consistent with `gdenv.toml`.