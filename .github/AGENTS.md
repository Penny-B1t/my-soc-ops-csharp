## Mandatory Development Checklist

- [ ] Lint: `dotnet format --check --include SocOps/`
- [ ] Build: `dotnet build SocOps/SocOps.csproj`
- [ ] Test: `dotnet test` (if tests exist)

## Project

Blazor WASM Social Bingo app. See [README.md](README.md) and [workshop/](workshop/).

## Commands

- Run: `dotnet run --project SocOps/SocOps.csproj` (http://localhost:5166)

## Architecture

Components in `Components/`, Services in `Services/`, Data/Models in `Data/`/`Models/`.

## Conventions

C# and Blazor standards. CSS: [.github/instructions/css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md). Design: [.github/instructions/frontend-design.instructions.md](.github/instructions/frontend-design.instructions.md).

## Workshop

VS Code Copilot Lab. Solutions in [.solutions/](.solutions/).
