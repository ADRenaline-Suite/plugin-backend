<p align="right">Idioma:&emsp;<a href="README.md" style="vertical-align:middle"><img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-off.svg" align="middle" style="vertical-align:middle"></a> <img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-on.svg" align="middle" style="vertical-align:middle"></p>

# Backend (`plugin-backend`)

Escribe el lenguaje ubicuo, un agregado y el servicio de aplicación que cumple un caso de uso. El código va en el lenguaje que el proyecto ya compila.

Las instrucciones están en inglés. El archivo que guarda el plugin sigue el idioma del pedido. Los archivos van en `adrenaline/backend/`.

## /back-language

Las palabras de un contexto, y las que no pertenecen a él.

## /back-aggregate

La raíz, la invariante y qué otros agregados se referencian solo por id.

## /back-application

Un caso de uso, el puerto en las palabras del dominio y el adaptador afuera. Un modelo de lectura aparece solo cuando leer y escribir ya difieren.

## Ayuda

## /back-help

El catálogo de este plugin. No escribe un archivo.

## Para quién es

Quien está colocando un caso de uso detrás de un puerto. El caso de uso queda en `plugin-project-manager`. El contrato HTTP queda en `plugin-apis`. La prueba queda en `plugin-qa-engineer`. La amenaza queda en `plugin-security`. Este plugin no copia sus skills.

## Qué incluye

Portable, para cualquier agente que siga [Agent Skills](https://agentskills.io/specification):

- `model-domain` escribe el lenguaje, el agregado y el servicio de aplicación.

Cursor y Claude Code: los commands de arriba. En Cursor, `/back-language`. En Claude Code, `/plugin-backend:back-language`.

- Un agente, `plugin-backend`. Sigue los skills de este plugin y dice cuándo pedir otro plugin. El método se queda en el skill.

Solo Cursor: las rules `output-folder`, `domain-before-framework`. Claude Code no carga rules. Las mismas restricciones están en los skills.

## Instalar

En Cursor, instala el plugin desde este repositorio en Customize.

En Claude Code:

```text
claude plugin marketplace add ADRenaline-Suite/plugin-backend
claude plugin install plugin-backend@plugin-backend
```

Para probar una copia local, arranca Claude Code con `claude --plugin-dir <ruta de este repositorio>`.

## Ejemplo

Pide `/back-aggregate` y nombra el caso de uso. El registro dice la invariante. El código que la exige se escribe en el árbol del proyecto. `references/dotnet.md` se lee solo cuando ese árbol ya compila C#.

## Configuración

El registro numerado va en `adrenaline/backend/`. El código se queda en el árbol que el proyecto ya compila. Un contexto nombrado va en `<subject>/`.

## Licencia

MIT. Copyright (c) 2026 Ricardo Plascencia.

