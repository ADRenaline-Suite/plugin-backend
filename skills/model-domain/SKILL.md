---
name: model-domain
description: Writes the ubiquitous language, one aggregate, and the application service for a use case.
---

<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="SKILL.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

[🏠 Backend](../../README.md)

# Writes the ubiquitous language, one aggregate, and the application service for a use case

The domain is written first. The framework is an adapter. A bounded context stays one model even when it is not its own process.

Source: Eric Evans, Domain-Driven Design (2003). Alistair Cockburn, Hexagonal architecture (2005). Community practice that still matches those sources: one transaction per aggregate, ports in the domain's words, CQRS only when reads and writes already diverge.

## Before writing

1. Read only the reference this command names: [language](references/language.md), [aggregate](references/aggregate.md), or [application](references/application.md).
2. When the project already has a `.csproj` or C# sources, also read [dotnet](references/dotnet.md) before writing code. Do not read it for any other language.
3. The use case is an accepted file or the case stated this turn. Without it, write nothing.

References: [language](references/language.md), [aggregate](references/aggregate.md), [application](references/application.md).

## Delivery

Code goes in the tree the project already compiles. The numbered record goes in the output folder. Do not choose a language. Do not add a framework the project does not already use.

Every file this skill writes goes in `adrenaline/backend/`, or in `outputDirs["plugin-backend"]` when `.cursor/adrenaline.json` gives a valid relative path. If `adrenaline/backend/` does not exist yet and `backend/` at the project root already has this plugin's `ORIGIN.json` or `STATUS.md`, keep writing there and say so.

When the person names one project, app, service, or domain, put that subject's file in `<subject>/`. A file about the whole product stays at the output root. `<NNN>` is the next free number in the whole output folder. The `archivo` cell is `<subject>/<file>` when there is a subject (`adrenaline/software-architect/008-adr-asunto-subcarpeta.md`).

Write `ORIGIN.json` beside `STATUS.md` when the folder is created, and again only if it is missing or a field differs. Fields: `suite` `ADRenaline-Suite`, `plugin` `plugin-backend`, `repository` `https://github.com/ADRenaline-Suite/plugin-backend`, `convention` `adr-001`. It is not an `<NNN>` file and it has no row in `STATUS.md`.

Do not invent a fact the person did not give. A required heading with no fact stays a gap and the file stays `proposed`. "None." fills a heading.

## Done

- [ ] Only the reference for this command was applied.
- [ ] The output folder, the subject subfolder, `ORIGIN.json`, and `STATUS.md` match the delivery rules.
- [ ] A missing required fact is a gap. The file stays `proposed`.

## Example

A request that names the piece and its source writes one file. A request missing that source writes nothing and names the gap.
