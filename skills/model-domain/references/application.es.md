# Servicio de aplicación

<p align="right">Idioma:&emsp;<a href="application.md" style="vertical-align:middle"><img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-off.svg" align="middle" style="vertical-align:middle"></a> <img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-on.svg" align="middle" style="vertical-align:middle"></p>

[🏠 Backend](../../../README.md)

El dominio llama a la base, o una clase junta todas las operaciones del sistema.

## Pasos

1. Un caso de uso es un servicio de aplicación. Carga el agregado, llama al comportamiento y pide a un puerto que lo guarde.
2. El puerto es una frase que el dominio diría (`facturas pendientes de este cliente`), no `findAll` con página y orden.
3. El adaptador que habla con la base, la cola u otra API HTTP vive fuera del dominio. Nombra el puerto. Nombra el adaptador solo si el proyecto ya tiene esa tecnología.
4. Separa un modelo de lectura solo cuando la persona dice que la forma de leer y la de escribir son distintas. Si no, un servicio atiende las dos.

## Reglas

1. No introduzcas un mediator, un bus o un ORM que el proyecto no usa.

## Plantilla

## Caso de uso

## Servicio

## Puerto

## Adaptador

## Modelo de lectura

## Assumed

## Done

- [ ] El caso de uso o la fuente que esta pieza pide está nombrada, o el archivo no se escribió.
- [ ] Cada título de arriba está lleno o marcado como hueco. `proposed` si queda un hueco.
- [ ] No se inventó nada: ni un campo, ni un error, ni una fecha, ni un rol, ni una base legal.
- [ ] La subcarpeta del asunto y `STATUS.md` siguen el skill.

Cierra la respuesta con qué se escribió, dónde, y qué sigue siendo un hueco.
