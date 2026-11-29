## Unreleased

### Changed

- Token budget (ADR 012): only critical rules stay `alwaysApply: true`. `finish-the-task`, `output-folder`, and craft rules are Agent decides. Help catalogs include a Token budget section.
# Changelog

## [Unreleased]

### Changed

- A missing input no longer stops the task. The plugin reads the project and creates that input from the request and its practice, in the same turn.

### Added

- One agent, `plugin-backend`. It follows this plugin's skills and names when to ask another plugin. The method stays in the skill.

## [0.0.1] - 2026-11-01

### Added

- Ubiquitous language, one aggregate, and one application service per use case.
- A .NET checklist that applies only when the project already compiles C#.
- Commands `/back-help`, `/back-language`, `/back-aggregate`, and `/back-application`.
