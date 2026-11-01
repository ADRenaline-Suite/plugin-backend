# Application service

<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="application.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

[🏠 Backend](../../../README.md)

The domain calls the database, or one class collects every operation of the system.

## Steps

1. One use case is one application service. It loads the aggregate, calls the behavior, and asks a port to save it.
2. The port is a sentence the domain would say (`outstanding invoices for this client`), not `findAll` with a page and a sort.
3. The adapter that talks to the database, the queue, or another HTTP API lives outside the domain. Name the port. Name the adapter only if the project already has that technology.
4. Separate a read model only when the person says the read shape and the write shape are different. Otherwise one service handles both.

## Rules

1. Do not introduce a mediator, a bus, or an ORM the project does not already use.

## Template

## Use case

## Service

## Port

## Adapter

## Read model

## Assumed

## Done

- [ ] The use case or the source this piece requires is named, or the file was not written.
- [ ] Every heading above is filled or marked as a gap. `proposed` when a gap remains.
- [ ] Nothing was invented: no field, no error, no date, no role, no legal basis.
- [ ] The subject folder and `STATUS.md` follow the skill.

Close the reply with what was written, where, and what is still a gap.
