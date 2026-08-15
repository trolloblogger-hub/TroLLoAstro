# TroLLoAstro

> A modern, bilingual, offline-first Windows astrology application that I am building step by step through VibeCoding.

![Version](https://img.shields.io/badge/version-0.26.0-5865F2)
![Status](https://img.shields.io/badge/status-local%20prototype-F79009)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4)
![Stack](https://img.shields.io/badge/.NET%2010-WPF-512BD4)
![Tests](https://img.shields.io/badge/tests-220%20passing-2E8B57)
![Languages](https://img.shields.io/badge/UI-BG%20%7C%20EN-8B5CF6)

## Why I am building TroLLoAstro

I am **TroLLoBlogger**, and TroLLoAstro exists because I need an astrology program like this myself. That is the simple and honest reason why the project started.

I am not trying to fight or replace the established astrology software that already exists. My goal is to build something that fits the way I want to work: modern, clear, comfortable, bilingual, modular, and able to grow over time. If it becomes useful to other people with needs similar to mine, that would make the project even more worthwhile.

TroLLoAstro is still an early local prototype. I prefer to build it through small, focused, verifiable milestones instead of presenting future ideas as finished features.

## How I build it: VibeCoding

The program and its code are being developed through **VibeCoding** as a collaboration between:

- **TroLLoBlogger** — creator, project owner, product vision, and the person with the real-world need for the application;
- **Codex** — programmer;
- **ChatGPT** — prompt engineer.

I define the direction, decide which milestone comes next, test the application as its intended user, and approve every step. Codex implements, verifies, and documents the code. ChatGPT helps me shape and structure the prompts and development tasks.

This is not traditional software development, and I do not pretend that it is. It is my way of turning a real personal need into working software by combining my ideas and decisions with AI-assisted engineering.

## Where the project is today

The current version is **0.26.0**, with milestones `ASTRO-001` through `ASTRO-026` completed.

TroLLoAstro currently provides:

- a real .NET 10 WPF desktop interface for Windows 10/11 x64;
- Bulgarian and English user interfaces with live switching and no restart;
- local persistence of the selected interface language;
- creating, viewing, editing, and confirmed deletion of people;
- versioned JSON storage in the current Windows user profile;
- conversion of a saved local birth moment to UTC through installed system timezone rules;
- explicit results for unknown timezones, nonexistent local times, and ambiguous local times;
- Julian Day calculation;
- Greenwich and Local Mean Sidereal Time calculations;
- mean obliquity of the ecliptic;
- tropical Ascendant, Descendant, Midheaven, and Imum Coeli calculations;
- tropical zodiac sign and degree-within-sign positions for all four principal chart angles;
- a read-only Charts workspace with its own explicit saved-person selection;
- a responsive vector preview with a circular frame, twelve zodiac sectors, and the available principal chart axes;
- explicit no-selection, unavailable, and partial-axis visual states;
- UI Automation metadata for the custom-drawn preview control.

## Progress by version

| Versions | Completed stage |
| --- | --- |
| `0.1.0` – `0.4.0` | Solution foundation, WPF shell, MVVM navigation, EN/BG localization, and saved language preference |
| `0.5.0` – `0.12.0` | Person and BirthData domain, create/list/details/delete/edit workflows, and local JSON storage |
| `0.13.0` – `0.20.0` | UTC resolution, Julian Day, sidereal time, obliquity, four principal angles, and tropical zodiac positions |
| `0.21.0` – `0.22.0` | One coherent Application snapshot and the read-only Charts workspace |
| `0.23.0` – `0.26.0` | Platform-neutral chart geometry and the first responsive WPF zodiac/principal-axis preview |

## Technology

- .NET 10
- C#
- WPF and XAML
- MVVM
- `Microsoft.Extensions.DependencyInjection`
- MSTest 4
- `.resx` localization
- `System.Text.Json`

The project does not currently use Electron, a browser frontend, cloud services, a database, or an external ephemeris package.

## Architecture

```text
TroLLoAstro.App
  -> TroLLoAstro.Application
  -> TroLLoAstro.Infrastructure
  -> TroLLoAstro.Rendering

TroLLoAstro.Application
  -> TroLLoAstro.Core

TroLLoAstro.Infrastructure
  -> TroLLoAstro.Application
  -> TroLLoAstro.Core

TroLLoAstro.Rendering
  -> TroLLoAstro.Core
```

- **App** — WPF presentation, MVVM, navigation, and localization.
- **Core** — WPF-independent domain model and pure astronomical calculations.
- **Application** — use cases, contracts, and the coherent derived-chart snapshot.
- **Infrastructure** — local JSON storage, logging, and timezone resolution.
- **Rendering** — WPF-independent normalized chart geometry.

The architecture is intentionally small and practical. I want clear ownership boundaries without adding abstraction layers just for the sake of looking complicated.

## Local data

During a normal unpackaged launch, TroLLoAstro stores its local data under:

```text
%LOCALAPPDATA%\TroLLoAstro\settings.json
%LOCALAPPDATA%\TroLLoAstro\people.json
```

TroLLoAstro is designed as an offline-first application. It does not currently send this data to a cloud service.

## Running the project locally

### Requirements

- Windows 10 or Windows 11 x64
- .NET 10 SDK

The project is currently verified with .NET SDK `10.0.301`.

### Restore and build

```powershell
dotnet restore .\TroLLoAstro.sln
dotnet build .\TroLLoAstro.sln -p:Platform=x64
```

### Run

```powershell
dotnet run --project .\src\TroLLoAstro.App\TroLLoAstro.App.csproj -p:Platform=x64
```

### Test

```powershell
dotnet test .\TroLLoAstro.sln -p:Platform=x64
```

The latest verified result is:

```text
Core             125 / 125
Application       24 / 24
Infrastructure    12 / 12
Rendering         43 / 43
App               16 / 16
─────────────────────────
Total             220 / 220
```

The full solution build completes with `0` warnings and `0` errors.

## What is not implemented yet

The current preview is a geometry foundation, not a finished natal chart. TroLLoAstro does not yet include:

- zodiac glyphs and labels;
- an inner zodiac ring;
- houses or house systems;
- planets or ephemeris positions;
- aspects;
- transit or synastry calculations;
- chart interaction, export, or printing;
- Swiss Ephemeris integration;
- an installer or production release.

## The next proposed step

`ASTRO-027 — Tropical zodiac sector midpoint geometry` would add exact typed midpoint directions for the twelve sectors as the foundation for future label placement. The task is proposed, but it is not active until I explicitly approve it.


## My development principles

- One approved milestone at a time.
- Small and understandable architectural boundaries.
- As few external dependencies as reasonably possible.
- Automated tests for domain logic, transformations, and state propagation.
- A real WPF smoke test whenever the user interface changes.
- A clear distinction between verified behavior and future ideas.

I want TroLLoAstro to grow carefully. I would rather have a smaller feature that genuinely works and is documented than a large list of impressive claims that have not been verified.
