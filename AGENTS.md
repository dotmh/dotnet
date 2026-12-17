# Repository Guidelines

## Project Structure & Module Organization

This repository is a C#/.NET project scaffold driven by Just recipes, rather than an application with checked-in source or tests.

- `justfile` defines solution, project, test, and workflow generation.
- `constants.just` holds the namespace, project suffixes, and update URL.
- `templates/` contains the GitHub Actions workflow and extra Git ignore rules copied into generated solutions.
- `.github/` contains ownership and Dependabot configuration.
- `README.md` documents setup and recipes; keep it aligned with recipe changes.

Generated projects live in root-level directories such as `DotMH.ExampleCli`, `DotMH.ExampleLib`, and their corresponding `Tests` directories. There is no dedicated asset directory.

## Build, Test, and Development Commands

Install Just and the .NET SDK before using the scaffold. The workflow template targets .NET `10.0.x`.

- `just --list` or `just help`: list available recipes.
- `just init-console-sln Example`: generate a console solution, library, tests, references, and CI workflow.
- `just init-library-sln Example`: generate a library solution with tests.
- `just init-webapi-sln Example` or `just init-gui-sln Example`: generate API or Avalonia solutions.

Run generation in a disposable copy of the scaffold. Inside a generated solution, use `dotnet restore`, `dotnet build --no-restore`, and `dotnet test --no-build --verbosity normal`. Run a console app with `dotnet run --project DotMH.ExampleCli`.

## Coding Style & Naming Conventions

Preserve four-space recipe indentation and existing Just conventions. Use uppercase snake case for configuration constants, hyphenated recipe names, and PascalCase project names. Keep user-configurable values in `constants.just`; preserve `NO_POSTFIX` in `justfile`.

Solution initialization generates an `.editorconfig`; follow it for generated C# code. No repository-level formatter or linter is configured.

## Testing Guidelines

Generated test projects use xUnit and the `Tests` suffix, for example `DotMH.ExampleLibTests`. No coverage threshold or test-method naming convention is configured. When changing recipes, generate each affected solution type in a fresh disposable copy and verify project references, build, and tests.

## Commit & Pull Request Guidelines

Follow the predominant Conventional Commits style: `feat:`, `fix:`, `docs:`, or `chore:` with a concise description. Pull requests should explain the affected recipes, expected generated output, and validation performed; link related issues when applicable. Follow `CODE_OF_CONDUCT.md`. Report vulnerabilities privately using `SECURITY.md`.
