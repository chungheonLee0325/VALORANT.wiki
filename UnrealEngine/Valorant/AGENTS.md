# Repository Guidelines

## Project Structure & Module Organization
- `Source/Valorant`: Main C++ module. Key folders: `AbilitySystem/`, `AgentAbility/`, `Weapon/`, `Player/`, `UI/`, `GameManager/`, `Web/`, `_DevTest/`.
- `Content/`: Unreal assets (maps, Blueprints, materials, etc.).
- `Config/`: Project settings (`DefaultEngine.ini`, `DefaultGame.ini`, `DefaultGameplayTags.ini`, `DefaultInput.ini`).
- Build artifacts live in `Binaries/`, `Intermediate/`, `Saved/`, `DerivedDataCache/` (do not commit).

## Build, Test, and Development Commands
- Open in Editor: Double‑click `Valorant.uproject` (UE5) or open from `UnrealEditor` → build the `Valorant` module.
- Generate VS solution: Right‑click `Valorant.uproject` → “Generate Visual Studio project files”.
- CLI build (Windows): `"<UE5>\Engine\Build\BatchFiles\Build.bat" UnrealEditor Win64 Development -Project="%CD%\Valorant.uproject" -WaitMutex`
- Run in Editor via CLI: `"<UE5>\Engine\Binaries\Win64\UnrealEditor.exe" "%CD%\Valorant.uproject"`
- Package (example): Use `RunUAT BuildCookRun` for your target platform as needed.

## Coding Style & Naming Conventions
- Follow Unreal C++ style: 4‑space indent, braces on new line, `PascalCase` for types/functions, `camelCase` for locals, `b` prefix for booleans.
- Class prefixes: `A` Actor, `U` UObject, `F` struct, `I` interface, `E` enum, `S` Slate.
- File names match class (e.g., `BaseWeapon.h/.cpp` in `Source/Valorant/Weapon/`).
- Logging: Prefer project helpers in `Source/Valorant/Valorant.h` — `NET_LOG(Category, Verbosity, TEXT("Message %d"), Value);` and `SCREEN_LOG(TEXT("Hint"));` for on‑screen debug.

## Testing Guidelines
- Add minimal Automation Tests (e.g., `IMPLEMENT_SIMPLE_AUTOMATION_TEST`) and `_DevTest/` harnesses. Run via Editor Automation or CLI: `UnrealEditor-Cmd.exe <uproject> -unattended -ExecCmds="Automation RunTests All; Quit"`.

## Commit & Pull Request Guidelines
- Commits: Use Conventional Commits (`feat:`, `fix:`, `chore:`, etc.). Examples seen: `feat:`, `fix:`, `chore:`. Keep subjects concise; use imperative mood.
- PRs: Include summary, linked issues, reproduction steps, test plan, and relevant screenshots/video (UI/gameplay). Note platform and network assumptions. Ensure builds succeed and configs don’t include per‑user settings.

## Security & Configuration Tips
- Never commit secrets or per‑user files. Keep credentials/endpoints in config that’s safe for source or inject via environment; prefer `Default*.ini` for non‑secret defaults.
- Respect `.gitignore`; do not commit `Binaries/`, `Intermediate/`, `Saved/`, `DerivedDataCache/`.

## Contributor Focus Areas (from README)
- GAS ability framework (`UBaseGameplayAbility`): state machine (Preparing → Waiting → Executing), follow‑up inputs, modular Projectile/GroundEffect, server‑authoritative execution/replication.
- Ability implementations: follow‑up input skills (Phoenix Blaze spline wall, Sage Barrier Orb preview/rotate/confirm) and instant skills (Jett Tailwind, KAY/O Flash).
- Spike gameplay: plant/partial‑defuse/defuse state machine and replication.
- Economy & shop: server‑validated purchases with data‑table‑driven UI.
- Input/HUD glue: `AgentInputComponent` tag routing to ASC and Waiting‑state HUD prompts.
- Future focus: new abilities under `Source/Valorant/AbilitySystem/Abilities/`, input/ASC refinements, multiplayer stability/logging (`NET_LOG`), and targeted Automation Tests for abilities, Spike, and shop flows.

