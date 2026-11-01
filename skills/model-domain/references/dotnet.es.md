# Lista .NET

<p align="right">Idioma:&emsp;<a href="dotnet.md"><img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-off.svg" align="middle"></a> <img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-on.svg" align="middle"></p>

Lee esto solo cuando el proyecto ya compila C#. No elige .NET.

- Conserva las capas que el proyecto ya tiene. No introduzcas Clean Architecture, MediatR ni EF en un proyecto que no los usa.
- El proyecto de dominio no referencia EF ni el stack HTTP.
- Un caso de uso es un handler solo si el proyecto ya usa un mediator. Si no, es el servicio de aplicación de [application](application.md).
- La autorización de un endpoint copia un requisito de `plugin-security`. No inventes un nombre de policy.
- Un bounded context que la persona nombró sigue siendo una carpeta o un proyecto que ya tienen. No partas un desplegable.

## Done

- [ ] Se vio un `.csproj` o fuente C# antes de aplicar este archivo.
- [ ] No se añadió un paquete que el proyecto no usara.
