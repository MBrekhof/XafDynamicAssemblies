# DX-262 round 1 (implementation): DevExpress 26.1.x -> 26.2.3

REVIEW ONLY. Do not change any file, run no state-changing git command, start no process and run no build.
Never open `appsettings.Development.json` or `appsettings.Local.json`.

## What is reviewed

- Repo `C:\Projects\XafDynamicAssemblies`, branch `chore/dx-26.2.3`, uncommitted working tree against `master`.
- Diff: `docs/reviews/2026-12-17-DX-262/round-1-implementation.diff` (3 files).
- Key files:
  - `XafDynamicAssemblies/XafDynamicAssemblies.Module/XafDynamicAssemblies.Module.csproj`
  - `XafDynamicAssemblies/XafDynamicAssemblies.Blazor.Server/XafDynamicAssemblies.Blazor.Server.csproj`
  - `XafDynamicAssemblies/XafDynamicAssemblies.Tests/Pages/AIChatPanel.cs`
- DevExpress 26.2.3 sources: `C:\Program Files\DevExpress 26.2\Components\Sources` (AI chat:
  `AI\DevExpress.AIIntegration.Blazor.Chat\Components\DxAIChatMessage.razor`). Package nuspecs:
  `C:\Program Files\DevExpress 26.2\Components\Offline Packages\<id>\26.2.3\<id>.nuspec`.
- Background on what 26.2 changes: `C:\Projects\_dx-snapshot\26.1.6-to-26.2.2-REPORT.md` (beta diff, source-read only).

## The change

1. All DevExpress packages 26.1.6 -> 26.2.3.
2. Pins raised to the 26.2.3 nuspec minimums (NU1605 otherwise): Microsoft.CodeAnalysis.* 5.0.0 -> 5.6.0 (the
   app compiles runtime entities with Roslyn in-process, `Module/Services/RuntimeAssemblyBuilder.cs`),
   Microsoft.EntityFrameworkCore.* 10.0.10 -> 10.0.16, Microsoft.Extensions.AI(.Abstractions) 9.7.1 -> 10.11.1.
3. Removed the direct `System.Security.Cryptography.Xml` 10.0.10 override (SEC-002): DevExpress.ExpressApp 26.2.3
   now requires >= 10.0.16 itself, so the override caused NU1605 and the build is warning-free without it.
4. Test page object `AIChatPanel`: 26.2's `DxAIChatMessage.razor:25` adds a visually hidden
   `<h4>Message from Assistant:</h4>` to every bubble, so whole-bubble `innerText` is never empty. Wait predicate
   and text getters now read only the `.dxbl-chatui-message-text` child. `GetLastResponseHtmlAsync` is unchanged.

Evidence so far: solution builds with 0 warnings / 0 errors; 58 browser-free unit tests pass (incl.
`GeneratedAttributeCompileTests`, Roslyn); `--updateDatabase` completed; E2E Phase01, 10, 11-mocked, 12 = 73/74
before the AIChatPanel fix, Phase11 18/18 after it; Phase02/04/05 (deploy + exit-42 restart) in progress.

## Accepted for now, do not report (unless this change makes one worse; then say how)

- `WebApiOptions.UseResourceDelta = false` stays (26.1 workaround; Phase10 OData CRUD passes with it).
- Every user and JWT is signed out once by the 26.2 `XafTokenVersion` claim: expected, dev-only app.
- DxAIChat `VisibleContentType` default `All`: `AIChatClient` returns text-only `ChatMessage`s, so there are no
  function-call or reasoning parts to show.

## Scope

The three changed files and anything in the repo that the version bumps can break (API use of DevExpress,
Roslyn, EF Core, Microsoft.Extensions.AI, LlmTornado's compatibility with M.E.AI 10.x). Not wanted: style, naming,
praise, features deferred to later cards. An empty findings list is the right answer when the change is sound; do
not pad.

## Questions

1. (No earlier rounds.) Does any code in the repo use an API that 26.2.3, Roslyn 5.6, EF Core 10.0.16 or
   Microsoft.Extensions.AI 10.11.1 removed, made obsolete or changed in behaviour, in a way the build would not
   catch (reflection, string type names, runtime-compiled source in `RuntimeAssemblyBuilder`/`GraduationService`)?
2. `AIChatPanel`: is there an assistant-bubble state in which `.dxbl-chatui-message-text` holds stale or
   placeholder text (streaming placeholder `" "`, tool-approval or loading-indicator messages) that would make the
   wait predicate return early? Check `DxAIChatMessage.razor`.
3. Does removing the `System.Security.Cryptography.Xml` override leave any project resolving a version below
   10.0.16 (e.g. the Tests project, or a path that does not go through DevExpress.ExpressApp)?
4. Is LlmTornado 3.8.49 compatible with Microsoft.Extensions.AI 10.11.1 (does it reference M.E.AI, and which
   version range)? Check the NuGet cache under `%USERPROFILE%\.nuget\packages\llmtornado`.
5. Every ASSUMPTION the change depends on: name the test that proves it, or say none exists.

## Finding format

Per finding: severity (BLOCKING: a leak, data loss, more open than the spec, injection, or a wrong claim the
change rests on; SHOULD-FIX; ACCEPTED-RISK), file and line, the concrete input that goes wrong, a fix, and
VERIFIED or ASSUMPTION.

Write findings as soon as you have them; be economical with tool calls.

The last line exactly: `BLOCKING: n, SHOULD-FIX: n, ACCEPTED-RISK: n`
