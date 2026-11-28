# AGENTS Guidelines for the current repository

## General
Before starting any task, read `../.github/.agents/AGENTS.md` if it exists and follow its instructions.
If and only if `../.github/.agents/AGENTS.md` does not exist, read `../.agents/AGENTS.md` if it exists and follow its instructions.

## Project
- .NET 8; ASP.NET Core REST API and Razor Pages (DeviceRepoAspNetCore).
- Controllers, models and persistence (MongoDB): DeviceControllerLib.
- Follow existing C# style, dependency injection, and nullable annotations.
- Keep controllers thin; access data through IAudioDeviceStorage.
- Preserve HTTP response behavior unless the task changes it.
- Keep REST API changes backward-compatible; RmqToRestApiForwarder, KafkaToRestApiForwarder and the React client depend on it.
- Update DeviceRepoAspNetCore/rest-api-documentation.md when the API contract changes.
- Keep credentials out of committed files and logs; MongoDB credentials come from `MongoDbSettings__*` environment variables.

## Verification
- Build prerequisites: `git submodule update --init --recursive` (msbuildLib) and the LibMan CLI; the web project invokes `libman restore`.
- Build: dotnet build AudioDeviceRepoServer.sln
- Unit tests: dotnet test Tests.NUnit/Tests.NUnit.csproj
- API checks: use the Postman collection in ServerTests.Postman/ when relevant.
- Report checks actually run and any failures.
