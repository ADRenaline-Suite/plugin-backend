# .NET checklist

<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle"> <a href="dotnet.es.md"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle"></a></p>

Read this only when the project already compiles C#. It does not choose .NET.

- Keep the layers the project already has. Do not introduce Clean Architecture, MediatR, or EF into a project that does not use them.
- The domain project does not reference EF or the HTTP stack.
- One use case is one handler only if the project already uses a mediator. Otherwise it is the application service from [application](application.md).
- Authorization on an endpoint copies a `plugin-security` requirement. Do not invent a policy name.
- A bounded context the person named stays a folder or a project they already have. Do not split a deployable.

## Done

- [ ] A `.csproj` or C# source was seen before this file was applied.
- [ ] No package was added that the project did not already use.
