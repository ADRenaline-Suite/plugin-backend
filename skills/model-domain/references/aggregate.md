# Aggregate

<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="aggregate.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

[🏠 Backend](../../../README.md)

Two objects change in one transaction when the business rule only needs one of them consistent.

## Steps

1. The root is the only object other code may hold. The person names it, or it is a gap.
2. The invariant is the rule that must be true after every change. Copy it from the use case. Do not add a rule to make the model look rich.
3. Another aggregate appears as an id. A second aggregate is not saved in the same transaction.
4. The record states the invariant. The code that enforces it goes in the project's source tree, in the language that tree already uses.

## Rules

1. Do not make a microservice out of the aggregate.

## Template

## Use case

## Root

## Invariant

## Referenced by id

## Assumed

## Done

- [ ] The use case or the source this piece requires is named, or the file was not written.
- [ ] Every heading above is filled or marked as a gap. `proposed` when a gap remains.
- [ ] Nothing was invented: no field, no error, no date, no role, no legal basis.
- [ ] The subject folder and `STATUS.md` follow the skill.

Close the reply with what was written, where, and what is still a gap.
