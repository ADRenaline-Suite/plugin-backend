---
name: model-domain
description: Escribe el lenguaje ubicuo, un agregado y el servicio de aplicación de un caso de uso.
---

<p align="right">Idioma:&emsp;<a href="SKILL.md" style="vertical-align:middle"><img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-off.svg" align="middle" style="vertical-align:middle"></a> <img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-on.svg" align="middle" style="vertical-align:middle"></p>

[🏠 Backend](../../README.md)

# Escribe el lenguaje ubicuo, un agregado y el servicio de aplicación de un caso de uso

El dominio se escribe primero. El framework es un adaptador. Un bounded context sigue siendo un modelo aunque no sea su propio proceso.

Source: Eric Evans, Domain-Driven Design (2003). Alistair Cockburn, arquitectura hexagonal (2005). La práctica de la comunidad que sigue coincidiendo con esas fuentes: una transacción por agregado, puertos en las palabras del dominio, CQRS solo cuando las lecturas y las escrituras ya divergen.

## Antes de escribir

1. Lee solo la referencia que nombra este command: [language](references/language.md), [aggregate](references/aggregate.md) o [application](references/application.md).
2. Si el proyecto ya tiene un `.csproj` o fuentes C#, lee también [dotnet](references/dotnet.md) antes de escribir código. No lo leas para otro lenguaje.
3. El caso de uso es un archivo accepted, el caso dicho en este turno, o uno escrito en este turno a partir del pedido y del código. Anota el escrito como supuesto y sigue.

References: [language](references/language.md), [aggregate](references/aggregate.md), [application](references/application.md).

## Entrega

El código va en el árbol que el proyecto ya compila. El registro numerado va en la carpeta de salida. No elijas un lenguaje. No añadas un framework que el proyecto no usa.

Cada archivo de este skill va en `adrenaline/backend/`, o en `outputDirs["plugin-backend"]` si `.cursor/adrenaline.json` da una ruta relativa válida. Si `adrenaline/backend/` aún no existe y `backend/` en la raíz del proyecto ya tiene el `ORIGIN.json` o el `STATUS.md` de este plugin, sigue escribiendo ahí y dilo.

Si la persona nombra un proyecto, una app, un servicio o un dominio, el archivo de ese asunto va en `<subject>/`. Un archivo de todo el producto se queda en la raíz de la salida. `<NNN>` es el siguiente número libre en toda la carpeta. La celda `archivo` es `<subject>/<file>` cuando hay asunto (`adrenaline/software-architect/008-adr-asunto-subcarpeta.md`).

Escribe `ORIGIN.json` junto a `STATUS.md` al crear la carpeta, y otra vez solo si falta o un campo difiere. Campos: `suite` `ADRenaline-Suite`, `plugin` `plugin-backend`, `repository` `https://github.com/ADRenaline-Suite/plugin-backend`, `convention` `adr-001`. No es un archivo `<NNN>` y no tiene fila en `STATUS.md`.

Lee primero el proyecto: código, reglas y archivos accepted. Un dato que la tarea necesita y el proyecto no tiene se escribe en este turno a partir del pedido y de la práctica de este plugin, se anota como supuesto y el trabajo sigue. Un dato de código que no se leyó queda "not observed". Una medición que nadie corrió, una cita que nadie dijo, una base legal que nadie dio y la frase de confirmación de una escritura remota se quedan en blanco. "None." llena un título que no aplica.

## Done

- [ ] Solo se aplicó la referencia de este command.
- [ ] La carpeta de salida, la subcarpeta del asunto, `ORIGIN.json` y `STATUS.md` coinciden con las reglas de entrega.
- [ ] Un dato que faltaba se creó a partir del pedido y de la práctica, o se dejó en blanco solo cuando aún no puede existir.

## Example

Un pedido que nombra la pieza escribe esa pieza. Un dato que falta se crea en este turno a partir del pedido y de la práctica. La tarea no se deja a medias.
