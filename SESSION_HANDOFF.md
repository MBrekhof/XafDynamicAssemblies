# Session Handoff — XafDynamicAssemblies

## Current Status: DX-262 (DevExpress 26.1.6 → 26.2.3) done on branch `chore/dx-26.2.3` (7a76671), pushed, NOT merged. Master is unchanged.
## Next: Martin decides two things on DX-262, then apply + merge:
1. Icons: (a, recommended) `ImageLoader.UseLegacyIconMapping = true` keeps 26.1 icons; (b) keep the new icon library and give Custom Class/Field/Action/Schema History an `ImageName`, and replace `Action_Import` (Import Schema, invisible in Blazing Dark's icon-only toolbar) and `Actions_EnterGroup` (AIChat), which render no icon.
2. Merge to master after 1 (recommended), or run the full E2E suite first.

### Session 2026-12-17 — DX-262 upgrade to 26.2.3

- Zero compile breaks. Pins raised to the 26.2.3 nuspec minimums: Roslyn 5.6.0, EF Core 10.0.16, M.E.AI 10.11.1.
  SEC-002's `System.Security.Cryptography.Xml` override removed (DX now requires ≥10.0.16; the old pin hit NU1605).
- `AIChatPanel` (tests): 26.2 adds a hidden "Message from Assistant:" h4 per bubble; helpers now read `.dxbl-chatui-message-text`.
- Verified: build 0 warnings; 58 unit tests; `--updateDatabase` OK; E2E Phase01/02/04/05/10/11-mocked/12 green.
  Not run: Phase03/06/07/08/09.
- Review: Mistral Vibe round 1 = 0/0/1 (`docs/reviews/2026-12-17-DX-262/`); the finding is DEAD-001 (Backlog):
  `Module.ResetForRestart`/`ClearSharedModelManagerCache` have no callers.
- Screenshots (untracked): `.playwright-mcp/262-light.png`, `262-blazingdark.png`. Docker Desktop was left running.

### Session 2026-09-09/10 — the fixing spree (loop session, Codex consulted per card)

Branch `fix/codex-review-2026-09` (merged to master as c8895ea after review, then deleted along
with the long-dead `feature/ai-schema-assistant`), 29 commits, one per card (shared files were
split by hunk), plus docs. Every card: plan or diff reviewed by Codex via the codex plugin
(`codex-companion.mjs task` for plans, `review --scope working-tree` for diffs); every catch
that changed the code is recorded in the DONE.md entry and the commit message. Board: all
cards in Review (SEC-003, AI-001 already confirmed Done by the user).

**Behaviour changes worth knowing before review (details in `docs/DONE.md`):**
- **Deploy never restarts into a broken state.** DDL failure (DATA-003) or compile failure
  (HOT-001) returns an error string from `ExecuteHotLoadAsync`; `SchemaChangeController`
  awaits it (`async void` Execute, the documented XAF Blazor shape) and shows an XAF error toast
  "Deploy aborted, …". The process keeps the previous type set. Degraded mode is now only
  reachable at process start.
- **Hot-load no longer loads the new assembly in the dying process** — `ValidateCompilation`
  only. `RegisterTypesInTypesInfo` is gone.
- **One validator.** `Module/Validation/MetadataValidator.cs` runs in `ValidateCompilation`,
  `Compile` (errors, not throw), `GenerateSource`/graduation (throw), and in the AI create/modify
  tools before commit. Identifier regexes anchor with `\z`. 63/61-char name caps (DATA-006).
- **Generated attributes were wrong for 26.1** (found by Codex while reviewing DATA-004): now
  `[DevExpress.ExpressApp.DC.FieldSize]` and `[ModelDefault("AllowEdit","False")]`;
  `GeneratedAttributeCompileTests` guards it.
- **A required reference on a populated table is refused** (DATA-003; Codex: "add as NULL"
  would break reads against the non-nullable Guid).
- **SchemaGuard (DATA-007)** skips fields whose column disagrees with the metadata; reasons in
  `validate_schema`. Three agreed deviations from the card (dangling ids only; FK retarget only
  for runtime targets; unknown PG types pass).
- **Tests:** `/_instance` per-process marker replaces the fixed restart sleeps; page objects
  auto-wait; 16 sleeps deleted; live AI tests report Skipped; DatabaseHelper refuses non-local
  DBs; Phase04 makes its own Customer; three real concurrent circuits in Phase08.

**Verification.** Full regression (non-live) on the branch: first run 191/4/1 → the 4 were
the Phase03 validation-toast race (fixed: bounded poll) and Phase04 Test_04 (fixed after a live
DOM check: the DetailView ribbon has no New, the nested grid's is a `dxbl-toolbar-item`); rerun
of Phase03+04 17/17, Phase07 8/8 incl. the new guard test. **Final full run with everything on
the branch (2026-09-10): 211 passed / 0 failed / 1 skipped (manual smoke), 35 min**; the 5 live
AI tests are excluded by the filter and report Skipped without a key.

**Suite counts:** see README's test table (Phase04 8, Phase07 8); unit tests: MetadataValidator
24, SchemaGuard 15, GeneratedAttributeCompile 1, StepValueConverter 10, MockLlm 7 + contract 1.

**Gotchas learned this session:**
- `dotnet build` fails while `run-server*.bat` runs (Module.dll locked by the server). Stop the
  server first; a scratch `server.ps1 start|stop` wrapper did that this session.
- A standalone rerun of a test that inserts bad metadata (Phase07 Test_01) leaves the row in
  the shared DB and the NEXT phase's deploy is (correctly) aborted by DATA-003. Clean up or run
  the phase to its cleanup.
- Playwright: `tr:has-text("Organization")` matched the Department row (NavigationGroup column).
- Git Bash heredocs with certain content fail to parse here; write scripts to a file and run.

---

### Session 2026-09-08 — Codex review carded, security wired

**Codex full-repo review** (27 findings) via the codex plugin. Every finding verified by three
parallel agents against source + installed DX 26.1 sources; all 27 hold, 8 re-graded. Cards
1554–1580 on the board.

**SEC-004 — XAF integrated security, shipped.** Template shape lifted from a fresh 26.1.4
Template Kit app at `C:\Projects\dxapplication2`; repo stays on 26.1.3. Admin / empty password
seeded in non-Release builds; OData needs a JWT from `POST /api/Authentication/Authenticate`.
Two non-obvious findings, in CLAUDE.md + memory: `Persist Security Info=True` on the Npgsql
string (DX MARS interceptor clones connections), and `--updateDatabase` once for new persistent
types (restart loop never runs the updater).

## How to Verify
```bash
dotnet build XafDynamicAssemblies.slnx        # 0 errors, 0 warnings
run-server-mock.bat                            # then wait ~30s before starting tests
dotnet test XafDynamicAssemblies/XafDynamicAssemblies.Tests --filter "Category!=LiveAI"
```

## Known Issues
- Server MUST be started via `run-server.bat`/`run-server-mock.bat` for deploy+restart (exit 42)
- A skipped required reference (SchemaGuard) leaves its NOT NULL column without a default:
  reads recover, inserts still fail until the metadata is fixed
- EF Core 10612 warning (Employee/Department navigation split) — harmless, accepted
