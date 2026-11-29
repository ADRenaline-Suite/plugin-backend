---
name: back-help
description: "ADRenaline. Help: catalog of plugin-backend (skills, rules, commands, agents)."
---

# Help — ADRenaline Backend

Print this catalog as the reply. Do not run any skill or command. Do not invent entries that are not listed. If a component was added to the plugin and is missing here, add one line from its frontmatter `description` and say the catalog was refreshed.

When this help command is the first command in the message, every command, skill, or rule named after it is the subject of the help. Do not run those names. Do not print the full catalog. For each name, in the order given, print its catalog line (the linked id and the sentence). When the README has a heading for that command, also print the paragraphs under that heading, up to the next heading. A skill name uses the skill's catalog line and the README group that names that skill, up to its first command heading. A name that is not in this catalog is one line: it is not in this plugin. Do not invent what it does, and do not write a file.

Write the sentences in the language of the request. Keep command names, file ids, and every URL unchanged. Every id is a markdown link to the GitHub URL on its line. Do not print a repository `name` as the visible label of a plugin.

Keep the section headings, in this order: Plugin, Commands, Skills, Rules, then Agents, Hooks, and MCP when the plugin has them, then Output, then Not in this plugin. The title and the Plugin line show `ADRenaline` plus the `displayName`, then one sentence on what the plugin does. Under Commands, group the lines by the skill named in the line. Each group opens with that skill name linked to its SKILL.md. One line per item: the linked id, then the sentence. Output links this plugin's GitHub repository under that same label. A plugin under Not in this plugin uses `ADRenaline` plus its short name, and links to `https://github.com/<owner>/<other-plugin>` only when that repository exists.

## Plugin

- [**ADRenaline Backend**](https://github.com/ADRenaline-Suite/plugin-backend/blob/main/README.md) — Writes the domain model and the application service, in the language the project already compiles.

## Commands

- [**/back-help**](https://github.com/ADRenaline-Suite/plugin-backend/blob/main/README.md) — This help (one-line catalog of the plugin).
- [**model-domain**](https://github.com/ADRenaline-Suite/plugin-backend/blob/main/skills/model-domain/SKILL.md) — Writes the ubiquitous language, one aggregate, and the application service for a use case.
- [**/back-language**](https://github.com/ADRenaline-Suite/plugin-backend/blob/main/skills/model-domain/references/language.md) — Ubiquitous language: the words of one context, and the words that do not belong in it.
- [**/back-aggregate**](https://github.com/ADRenaline-Suite/plugin-backend/blob/main/skills/model-domain/references/aggregate.md) — Aggregate: the root, the invariant, and what is referenced only by id.
- [**/back-application**](https://github.com/ADRenaline-Suite/plugin-backend/blob/main/skills/model-domain/references/application.md) — Application service: one use case in, the port it needs, the adapter outside.

## Skills

- [**model-domain**](https://github.com/ADRenaline-Suite/plugin-backend/blob/main/skills/model-domain/SKILL.md) — Writes the ubiquitous language, one aggregate, and the application service for a use case.

## Rules


- [**output-folder**](https://github.com/ADRenaline-Suite/plugin-backend/blob/main/rules/output-folder.mdc) — Agent decides. Every file goes in `adrenaline/backend/` (or outputDirs["plugin-backend"] in .cursor/adrenaline.json).
- [**finish-the-task**](https://github.com/ADRenaline-Suite/plugin-backend/blob/main/rules/finish-the-task.mdc) — Agent decides. Finish the task. A missing input is created from the project and the practice. Plugins do not stop each other.

- [**domain-before-framework**](https://github.com/ADRenaline-Suite/plugin-backend/blob/main/rules/domain-before-framework.mdc) — Agent decides. The model is the language and the invariants. The contract, the test, and the threat stay in their plugins.

## Agents

- [**plugin-backend**](https://github.com/ADRenaline-Suite/plugin-backend/blob/main/agents/plugin-backend.md) — Use when the request asks for the ubiquitous language, an aggregate, or the application service of a use case.

## Token budget

- **FIXED-TAX** — This plugin: `0` tokens from `alwaysApply: true` rules (unless noted below). Suite target: under ~1500 tokens/turn across installed plugins. See `adrenaline/software-architect/012-adr-presupuesto-contexto-tokens.md`.
- Rules listed above are **Agent decides** (`alwaysApply: false`) unless a line says **Always**.
- **⚠️ HEAVY** — Prefer a dedicated chat for large references or multi-file design/architecture/context refreshes. Do not mix with unrelated implementation.
- Skills and subagents do not inject their full body every turn; cost appears when they are used.

## Output

- Repository: [**ADRenaline Backend**](https://github.com/ADRenaline-Suite/plugin-backend).
- Folder: `adrenaline/backend/`. One named subject goes in `<subject>/`. `<NNN>` is monotonic across the whole folder.

## Not in this plugin

- Use case → ADRenaline plugin-project-manager.
- HTTP contract → ADRenaline plugin-apis.
- Test scenario → ADRenaline plugin-qa-engineer.
- Threat model → ADRenaline plugin-security.
