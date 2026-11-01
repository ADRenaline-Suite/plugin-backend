# Agregado

<p align="right">Idioma:&emsp;<a href="aggregate.md" style="vertical-align:middle"><img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-off.svg" align="middle" style="vertical-align:middle"></a> <img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-on.svg" align="middle" style="vertical-align:middle"></p>

[🏠 Backend](../../../README.md)

Dos objetos cambian en una transacción cuando la regla de negocio solo necesita que uno de ellos sea consistente.

## Pasos

1. La raíz es el único objeto que el resto del código puede guardar. La persona la nombra, o es un hueco.
2. La invariante es la regla que debe ser cierta después de cada cambio. Cópiala del caso de uso. No añadas una regla para que el modelo se vea rico.
3. Otro agregado aparece como un id. Un segundo agregado no se guarda en la misma transacción.
4. El registro dice la invariante. El código que la exige va en el árbol del proyecto, en el lenguaje que ese árbol ya usa.

## Reglas

1. No conviertas el agregado en un microservicio.

## Plantilla

## Caso de uso

## Raíz

## Invariante

## Referenciado por id

## Assumed

## Done

- [ ] El caso de uso o la fuente que esta pieza pide está nombrada, o el archivo no se escribió.
- [ ] Cada título de arriba está lleno o marcado como hueco. `proposed` si queda un hueco.
- [ ] No se inventó nada: ni un campo, ni un error, ni una fecha, ni un rol, ni una base legal.
- [ ] La subcarpeta del asunto y `STATUS.md` siguen el skill.

Cierra la respuesta con qué se escribió, dónde, y qué sigue siendo un hueco.
