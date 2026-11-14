<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="README.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

# Backend (`plugin-backend`)

Writes the ubiquitous language, one aggregate, and the application service that fulfills a use case. The code goes in the language the project already compiles.

The instructions are in English. The file the plugin saves follows the language of the request. Files go in `adrenaline/backend/`.

## /back-language

The words of one context, and the words that do not belong in it.

## /back-aggregate

The root, the invariant, and what other aggregates are referenced only by id.

## /back-application

One use case, the port in the domain's words, and the adapter outside. A read model appears only when reads and writes already differ.

## Help

## /back-help

The catalog of this plugin. It does not write a file.

## Who it is for

Someone who is placing a use case behind a port. The use case stays with `plugin-project-manager`. The HTTP contract stays with `plugin-apis`. The test stays with `plugin-qa-engineer`. The threat stays with `plugin-security`. This plugin does not copy their skills.

## What it includes

Portable, for any agent that follows [Agent Skills](https://agentskills.io/specification):

- `model-domain` writes the language, the aggregate, and the application service.

Cursor and Claude Code: the commands above. In Cursor, `/back-language`. In Claude Code, `/plugin-backend:back-language`.

- One agent, `plugin-backend`. It follows this plugin's skills and names when to ask another plugin. The method stays in the skill.

Cursor only: rules `output-folder`, `domain-before-framework`. Claude Code does not load rules. The same restrictions are in the skills.

## Install

In Cursor, install the plugin from this repository in Customize.

In Claude Code:

```text
claude plugin marketplace add ADRenaline-Suite/plugin-backend
claude plugin install plugin-backend@plugin-backend
```

To try a local copy, start Claude Code with `claude --plugin-dir <path to this repository>`.

## Example

Ask `/back-aggregate` and name the use case. The record states the invariant. The code that enforces it is written in the project's source tree. `references/dotnet.md` is read only when that tree already compiles C#.

## Configuration

The numbered record goes in `adrenaline/backend/`. The code stays in the tree the project already compiles. One named context goes in `<subject>/`.

## License

MIT. Copyright (c) 2026 Ricardo Plascencia.

