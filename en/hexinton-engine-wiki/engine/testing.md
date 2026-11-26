# Testing and Failure Handling

Status: current public technical guide.

Scripts that read or modify another process should be tested against a controlled target before use
with a real game.

## Static checks and test runs

Studio's **Problems → Validate game** and the assistant's `validate_package` use shared static
checks without Apply or code execution. Reports include manifest, entries, hosted binding, native
dependency and Lua/JavaScript parse results. AA and runtime behavior are explicitly unrun. Failed
user Apply opens Problems and rejects static failures before lifecycle changes. File diagnostics
open the normal editor with revision-aware locations. See [Studio AI Assistant](../../start-here/getting-started/studio-ai-assistant.md#checks-and-error-feedback)
for the check limits and saved/applied error feedback.

Use Studio's **Tests** tab or the assistant's `run_package_tests` for separate behavioral results.
A syntax pass cannot establish that host functions exist, imports resolve at runtime, addresses are
correct, or cleanup restores memory.
Test declaration discovery is also performed by the test runner. A package can pass static
validation while `tests/studio.tests.json` references a missing test file; run the tests and inspect
their discovery result before treating the suite as verified.

## What to test

Test the operations your package actually performs, in proportion to its size. For most trainer
features one integration case is enough: run the production action against the controlled target,
check the bytes or value it wrote, then run the off/disable path and check the original state is
back. Add a unit case when the package has pure logic worth checking on its own (conversions,
clamping, parsing). A metadata- or UI-only change needs `validate_package`, not invented tests.

Add the checks below only when the package has the matching behavior:

| If the package... | Also check |
| --- | --- |
| takes action arguments | a valid value and one malformed value |
| exposes an explicit input/button action | submit through the declared widget; repeat the same value and inspect both results |
| scans for an AOB | the scan finds the seeded pattern; a missing pattern fails the action |
| follows a pointer chain | the resolved field; an unreadable pointer fails the action |
| installs a hook | the jump/cave bytes, and that off restores the original instruction |
| runs a timer or service | it stops and is destroyed on off/disable |
| depends on another package | the dependency's declared API, not its private names |
| has cleanup that can run before "on" | disable succeeds when the feature was never turned on |

Do not build test suites for situations the package does not handle (partial writes, foreign
patches, detach races) or add recovery code just so there is something to test.

The repository includes fake process, memory integration, Lua runtime, address resolver,
`AssemblyScript`, package host, dependency, and lifecycle tests. Use those tests as behavioral
examples when adding a new runtime feature.

## UE4SS Packages

Verify framework provisioning, on-demand load, finite entrypoints, serializable results, managed cleanup, service events and structured failures. Then test in an active game world: local-player selection, missing pawn, respawn, travel/save loading, repeated enable/disable and detach. The [location sample](samples/ue4ss-player-location.md) provides a bounded query/action/service exercise.

Native bridge fixtures inject a test DLL and run actual transport/lifecycle code with mocked reflection. They do not prove a game's APIs or complete client provisioning. Package UE4SS runs use a declared support-package distribution or the installed default (`<application>/components/ue4ss`); test selection, asset validation and conflicting declarations. See [package-provided runtimes](ue4ss-package-runtime.md). Studio test declarations accept `lua`, `js` and `command`; no `ue4ss` case runtime was added. Test pure host transformations with Lua cases and qualify Unreal operations through the prepared runtime/live attachment. Only a declared support package carries a custom distribution; ordinary fixture snapshots do not implicitly provide one.

## Package test declaration

Create `tests/studio.tests.json` inside the package. This is a separate test declaration; do not add
an unsupported `tests` field to `package.json`. Example:

```json
{
  "schemaVersion": 1,
  "cases": [
    { "id": "clamp-boundaries", "kind": "unit", "runtime": "lua", "entryFile": "tests/unit.lua" },
    { "id": "memory-restoration", "kind": "integration", "runtime": "lua", "entryFile": "tests/memory.lua", "timeoutMs": 10000 }
  ]
}
```

Each case has a unique `id`, `kind` (`unit` or `integration`), `runtime` (`lua`, `js`, or `command`)
and optional `timeoutMs` (default 10000; allowed 100–120000). Ordinary Lua/JS cases require an existing
package-relative `entryFile`; `entrySymbol` defaults to `runTest`. An integration Lua case with
ordered `steps` does not need a case-level `entryFile`. JS `capabilities` optionally
declare the existing application runtime capabilities the test uses. Entries may not escape the
package. Declarations are limited to 100 cases and 128 KiB.

`run_package_tests(packageId, kind="all")` captures the selected package's installed dependency
closure. Changing files during capture rejects the run with `test_snapshot_changed`; save and run
again. Unrelated packages are not copied or initialized. Missing dependencies are explicit failures.
Each case uses its own copied files and fresh process, including between two cases of one suite.
The runner never Applies, enables, or changes the user's live game session. Test code and custom
commands retain their normal tool access; this mechanism is not an operating-system sandbox.

While fixing a failure, the assistant can rerun specific cases with
`run_package_tests(packageId, kind="all", caseIds=["case-id", ...])`. `caseIds` takes 1–100 unique
case IDs and selects them from the captured declaration in memory; `tests/studio.tests.json` is not
changed. The run reports only the selected cases, adds no missing-suite entries, and is marked
`partial: true` with its `caseIds` in the tool result and in test history, so a partial pass is never
the package's full result. Unknown IDs fail with `test_case_unknown`, listing the declared IDs, and
nothing runs; an ID whose kind does not match a `unit` or `integration` filter fails with
`test_case_kind_mismatch`. Run the full suite without `caseIds` before reporting the package done.

Tool calls in one assistant turn run concurrently, so write files and run tests in separate turns.
An assistant run first waits until the saved package closure is unchanged across two reads about one
second apart (at most about 10 seconds; otherwise `test_inputs_unsettled` and nothing runs). If a
saved input changes while cases execute, the run is `incomplete` with `test_inputs_changed`: its
case results are withheld and only `withheldResults` reports how many there were. Rerun after the
writes finish.

The context passed to tests contains:

| Field | Meaning |
| --- | --- |
| `packageRoot` | Absolute path to this case's disposable package copy. |
| `scriptsRoot` | Captured packages directory; dependencies live under their package IDs. |
| `fixture` | `null` for unit cases; owned controlled target metadata for integration cases. |
| `helpers` | Versioned test-only modules: `version`, `luaFile`, `jsModule`. See [Package Test Helpers v1](package-test-helpers.md). |

Lua tests may return a function or a table with the entry symbol, or define that global symbol.
JavaScript tests export the entry symbol from their module. A thrown error/assertion or a returned
`false` fails the case; other returned values are diagnostic results, not assertion counts enforced
by Studio. Tests must exercise production code rather than repeating its implementation.

For a package with `lua/health.lua` returning a module with `clamp(value, maximum)`, a unit test is:

```lua
return function(ctx)
  local health = dofile(ctx.packageRoot .. '/lua/health.lua')
  assert(health.clamp(150, 100) == 100, 'clamp above max')
  assert(health.clamp(-10, 100) == 0, 'clamp below zero')
  assert(health.clamp(50, 100) == 50, 'valid value')
end
```

For JS, import production code normally, for example `import { clamp } from '../math.mjs'` in
`tests/unit.mjs`, and export `runTest(ctx)` with assertions that throw on a mismatch. Existing JS
module resolution and capability rules apply. TypeScript compilation is not built into this runner.

Unicode Windows working directories, Lua test entry filenames and entry symbols are supported.
The driver quotes Lua strings as UTF-8 byte escapes; context JSON can contain Unicode escapes.
`dofile`/`loadfile` imports and diagnostic filenames preserve UTF-8. Other stock Lua filesystem APIs
retain their own filename behavior; see [file loading](lua-runtime-utilities-api.md#loadfile-and-dofile).

[Package Test Helpers v1](package-test-helpers.md) supplies readable assertions, scoped temporary
mocks and cleanup, plus native Lua memory capture/restoration. Tests load these explicitly from
their context. Use the lifecycle examples there to check repeated enable/disable and failed enable
cleanup against actual production code. They are test utilities, not a scaffold generator or an
automatic lifecycle runner.

## Controlled integration target

An integration case can select the target architecture inside `fixture`:

```json
"fixture": { "architecture": "x86", "modules": [{ "name": "game.dll", "size": 65536 }] }
```

`architecture` accepts `"x86"` or `"x64"`; omission defaults to x64. `null` and other values are
invalid. An x86 case launches a real 32-bit process and loads matching 32-bit named modules;
the module declarations and action steps otherwise keep their existing format. The x86 context
reports `architecture: "x86"` and `pointerSize: 4`, and `targetIs64Bit()` returns false.

Choose the source game's bitness when the installed runner provides it. Testing literal x86 bytes
in an x64 process can check those bytes and restoration, but does not test the x86 assembler mode,
calling convention or execution. Do not change production registers or instruction encodings to
make a test for another architecture pass.

Prepared builds support x86 when they include `studio_test_target_x86.exe`,
`ce_test_module_fixture_x86.dll` and `ce_test_module_large_fixture_x86.dll`. Older builds may provide
only x64. The conversion worker's `get_engine_info` reports `test_fixture_architectures`; it adds x86
only when all three files are present. That worker rejects an unavailable x86 request with
`fixture_architecture_unavailable` before starting a native test process. It never silently uses
x64. A missing test target is a fixture limitation, not proof that the production engine lacks the
gameplay capability. Prepare a matching runner and test the same package again.

Every integration case receives a fresh owned target process, never the actual game. Its 256-byte
allocation contains the 16-byte ASCII signature `HEXMODTESTPLAYER`, a pointer at
`signatureAddress + 16` to the player, and a pointer at `playerAddress + 32` to stats.
`fixture` provides `pid`, `baseAddress`, `size`, `signatureAddress`, `playerAddress`, and `statsAddress`.
At stats, 32-bit health is at `+0`, maximum health at `+4`, and gold at `+16`, initially 100 each.
These addresses are fixture contracts, not game offsets.
Use the supplied addresses instead of assuming where the fixture placed its player or stats.
If a test builds a different pointer graph inside the allocation, check every cell and record fits
within `baseAddress .. baseAddress + size`, preserve the fixture's signature/pointers/stats, and
restore all modified bytes. Overlapping a synthetic vitals record with fixture gold can make a
resolver test appear correct while corrupting unrelated state.

For a production module exposing `setHealth(statsAddress, value)` that clamps to max and returns
the resulting health:

```lua
return function(ctx)
  local health = dofile(ctx.packageRoot .. '/lua/health.lua')
  local stats = ctx.fixture.statsAddress
  local original = readInteger(stats)
  local ok, failure = pcall(function()
    assert(readPointer(ctx.fixture.signatureAddress + 16) == ctx.fixture.playerAddress)
    assert(readPointer(ctx.fixture.playerAddress + 32) == stats)
    assert(health.setHealth(stats, 150) == 100, 'must clamp to maximum')
    assert(health.setHealth(stats, 50) == 50, 'must write requested health')
  end)
  writeInteger(stats, original)
  assert(readInteger(stats) == original, 'must restore memory')
  assert(ok, failure)
end
```

Import dependencies explicitly from `ctx.scriptsRoot`. Lua uses the native runtime attached to the
owned target (unit Lua attaches only to its own worker). Ordinary entry-file cases do not automatically
call the production package's enable/disable hooks. Use the host-driven control steps below to test
the player's real toggle, or explicitly invoke hooks when testing a module's own exports.
Assert the effects and cleanup. Test pure address-independent logic separately, replacing
host/dependency functions where needed. Fixture tests cannot establish that real-game AOBs or
offsets are correct. Named test modules support the bounded layouts below; game behavior and
automatic AA/.NET framework discovery are not emulated.

Allocations near a fixture address can fail intermittently on a busy machine. `alloc(name, size,
near)` or `allocateMemory(size, near)` may report "Unable to reserve memory near target address" or
return a block below the module or beyond the reach of a 5-byte `jmp`, and the same unchanged case
passes on the next run. Batch runs saw this in about one run in three for packages that allocated a
separate cave per hook. Re-run a failing case once before treating it as a package bug. To make
such tests stable: allocate one block near the module and carve every hook's cave from it, retry a
failed or out-of-range near allocation with other hints (for example 1 MiB steps above the module,
checking the jump distance each time), and keep each case to a few allocations. Never remove the
production distance check to make a test pass.

## Named game memory and real control steps

An integration `lua` or `command` case may declare `fixture.modules`. The owned target loads a
small data-only test DLL using each requested game filename. Windows lists these as real modules;
the ordinary engine module lookup, AOB scanner, reads and writes run unchanged. These are test
modules, not the game's executable or gameplay.

```json
{
  "fixture": {
    "modules": [
      { "name": "game.exe", "size": 65536 },
      { "name": "DarkSoulsIII.exe", "size": 83886080,
        "committedRanges": [{ "offset": 74874880, "size": 8192 }] }
    ]
  }
}
```

`size` selects the test image. Up to 128 MiB the owned target copies a template DLL: the small
template has 64 KiB of zero-filled data and the large template 128 MiB (each file is only 2.5 KiB on
disk; Windows supplies zero-filled memory as it is used). The returned image size may be larger than
the requested size. Larger modules, up to 1 GiB on x64 and 512 MiB on x86, are generated data-only
images of exactly the requested size, so a fixed offset such as `game.exe+0x87EBB5C` exists in the
fixture as in the game. Their zero range is a read-only file-backed section in a sparse file, so a large module
costs neither disk space nor commit charge beyond the pages made writable; the worker deletes the
module copies when the case ends. Optional `committedRanges` selects the pages made writable. For a generated
module (above 128 MiB) it also makes every other page inaccessible: declare the ranges the test seeds
or the package writes (for example the first 4 MiB of `dataAddress` and each fixed offset) so a large
module costs only the memory it uses, and AOB scans skip the rest exactly as they skip unreadable game
pages. Without `committedRanges` the whole module is writable. Ranges must be positive and inside the
requested span. At most 32 unique module names and 1024 ranges are supported. Named memory is not
currently supported by JavaScript test cases.

`ctx.fixture.modules` contains `{name, base, size, dataAddress, dataSize}` in declaration order.
Use `base + sourceOffset` for an original module-relative address. Place AOB sample bytes inside
`dataAddress .. dataAddress + dataSize`, for example
`writeBytes(ctx.fixture.modules[1].dataAddress + 0x80, 0x8B, 0x00, 0x41, 0x54, 0x90, 0x90)`.
The area at the image base contains real DLL headers; do not overwrite those when seeding a scan.
Pointer values must describe the source's exact chain. Keep MaxHP and HP separate when the source
uses separate fields.

An x64 template-sized module may declare `"nativeExports": ["hl_hbkeys"]`. Studio then loads its
owned native-export fixture under the requested module filename and verifies every declared export
exists before the test starts. The fixture's `hl_hbkeys` export aliases `dataAddress`, so the test can
plant source bytes there and exercise `openProcess():exportAddress` plus an export-bounded scan. Unknown,
duplicate, non-ASCII, x86 or oversized declarations fail. This proves the package's native-export
lookup path against an independent DLL; it does not prove the real game's export or surrounding bytes.

For the player's actual toggle, declare an integration Lua case with ordered steps:

```json
{
  "id": "player-toggle", "kind": "integration", "runtime": "lua",
  "fixture": { "modules": [{ "name": "game.exe", "size": 65536 }] },
  "steps": [
    { "kind": "lua", "entryFile": "tests/setup.lua" },
    { "kind": "toggle", "widgetId": "example.package/feature", "enabled": true },
    { "kind": "lua", "entryFile": "tests/check-on.lua" },
    { "kind": "toggle", "widgetId": "example.package/feature", "enabled": false },
    { "kind": "lua", "entryFile": "tests/check-off.lua" },
    { "kind": "cleanup" },
    { "kind": "lua", "entryFile": "tests/check-cleanup.lua" }
  ]
}
```

The case allows 1–100 steps. A `lua` step uses a package-relative `entryFile` and optional
`entrySymbol` (default `runTest`), with the same context and owned target throughout the case.
Lua seeds or asserts memory, then returns to the host. A `toggle` step uses the compiled
`frontend.hosted` widget identified by `package-id/widget-id`, selects its declared on/off action,
and executes the actual manifest runnable through the same command builder as the app. It supplies
the app's empty parameter object `{}`; fixture addresses are not action arguments. A Lua action
therefore receives its normal single parameter table, not a positional test address. A `cleanup`
step runs the package's declared lifecycle disable through the host with `{}`. Check the resulting
memory afterward; calling cleanup alone is not an assertion.

A [toggle with a value](trainer-controls.md#toggle-with-a-value) turned on by a `toggle` step receives
`{ "<valueParameter>": <default> }`, like the app before the player changes the value. Add a numeric
`value` to an `"enabled": true` step to turn it on at that value, or to re-apply a new value while it
is on, exactly as the app does when the player moves the slider:

```json
{ "kind": "toggle", "widgetId": "example.game-speed/game-speed", "enabled": true, "value": 3 }
```

The value must be within the widget's `constraints`; `value` on an `"enabled": false` step, or on a
toggle without a value, is rejected as an invalid test.

An `action` step uses a non-toggle widget's compiled write binding. A number control takes a numeric
`value`; text takes a string. A select takes the option's label string, which the host resolves to
its declared value. The host puts the result under `write.valueParameter`. An ordinary button
omits `value` and sends `{}`. For example:

```json
{ "kind": "action", "widgetId": "example.add-currency/add-currency", "value": 500 }
```

With `write: { "action": "add-currency", "valueParameter": "amount" }`, this invokes the manifest
action with `{ "amount": 500 }`. Repeat that step to check a repeatable command; a test-only direct
call such as `addCurrency(500)` would use the wrong signature. Step evidence contains the actual
selected widget, runnable and parameter object. Check that evidence alongside the memory assertions.
The complete [input/button example](trainer-controls.md#input-with-an-explicit-button) includes a
repeated-value integration case. This host check does not exercise browser typing, blur or keyboard
events; those interaction checks belong to frontend tests and a rendered UI inspection.

A `hotkey` step holds or releases one of the package's declared native hotkeys in the owned test
process, then waits so the engine samples it and package timers run:

```json
{ "kind": "hotkey", "hotkeyId": "fly-up", "state": "down", "waitMs": 300 }
```

`state` is `down` or `up` and `waitMs` is 0–5000 (default 100). Turn the owning toggle on first,
assert the held effect with a Lua step, then release the key. See
[native hotkeys](native-hotkeys.md#testing).

### Allocations, a stand-in Unity runtime and pointer paths

A fixture can provide memory the game would have outside its modules. `fixture.allocations` reserves
read/write/execute memory in the owned target:

```json
"allocations": [
  { "name": "jit-code", "size": 65536, "minAddress": 140668768878592, "maxAddress": 140737488289792 },
  { "name": "heap", "size": 4096 }
]
```

`address` places an allocation exactly (64 KiB aligned). Otherwise it is placed at the lowest free
address in `[minAddress, maxAddress)`, or anywhere when both are absent. Use a range for scripts that
scan an absolute address range, for example Unity JIT code with
`aobScanRegion(name, 7FF000000000, 7FFFFFFFFFFF, ...)`: plant the pattern in the allocation and the
production scan finds it there. Up to 64 allocations of at most 256 MiB each are supported.
`ctx.fixture.allocations` lists `{name, address, size}` in declaration order.

`fixture.managed` loads a stand-in Unity runtime under the real runtime's module name
(`GameAssembly.dll` for `il2cpp`, `mono-2.0-bdwgc.dll` for `mono`) with the classes and methods the
case declares. The production `managed.attach()` lookups attach to it exactly as to a game:

```json
"managed": { "runtime": "mono", "classes": [
  { "name": "Game.Player", "methods": [{ "name": "TakeDamage", "codeSize": 1024 }] },
  { "name": "Game.World/Spawner", "methods": [{ "name": "Tick", "parameters": ["System.Int32"] }] }
] }
```

Class names use the `managed.*` class path grammar (`namespace.Name`, nested classes joined with
`/`). Each method owns an executable code block of `codeSize` bytes (16–65536, default 4096) filled
with `int3`; seed the bytes a script scans for or restores there. `ctx.fixture.managed` contains
`{runtime, module, methods}` and each method `{class, name, address, size}`. The stand-in runtime
answers name, signature and code-address lookups; it does not execute managed code, so field values
and method calls (`rt:invoke`) are not part of it.

A `lua` step with `"dependsOnPackage": true` runs as a dependent of the package under test: the package
is enabled first if it is not already, and the package's registered symbols resolve in the step's
Lua, as in a package that declares the dependency. Use it to set up what the running game provides
behind a package's pointers, for example linking an unset `[pPlayer]` to fresh memory before an
action that writes `[[pPlayer]+0xE0]+0x28`, and to read back the value the action wrote:

```json
{ "kind": "lua", "entryFile": "tests/it.lua", "entrySymbol": "chains", "dependsOnPackage": true },
{ "kind": "action", "widgetId": "example.package/set-health", "value": 100 },
{ "kind": "lua", "entryFile": "tests/it.lua", "entrySymbol": "checkHealth", "dependsOnPackage": true }
```

`cleanup` releases these steps' drivers before it disables the package. The option is accepted only
on `lua` steps.

These capabilities exist so that a test reproduces the game's conditions instead of expecting an
error. A feature whose fixture cannot provide something it needs should be reported as a fixture
limitation; do not mark the step with `expectError` to make the case pass.

### Custom surface command steps

For a custom HTML interface, use `surfaceCommand` instead of calling its Lua entry directly from
a test. This step resolves the surface's compiled command alias using the same resolver as the
player's command and invokes the real manifest action with the supplied JSON object:

```json
{
  "kind": "surfaceCommand",
  "surfaceId": "example.item-spawner/inventory",
  "commandAlias": "giveItem",
  "arguments": { "itemId": "00061A80", "quantity": 30 }
}
```

`surfaceId` is the host's complete `package-id/surface-id`, while `commandAlias` is the local
binding name under that surface's `bindings`. It must expose a `command`; a query alias or a raw
runnable ID cannot bypass the declared binding. `arguments` is required and must be an object;
use `{}` for an action with no arguments. The engine performs the action's normal parameter checks.
Use exactly the object the interface sends through `sdk.commands.execute`, without adding fixture
addresses or test-only parameters.

Lua steps still seed and inspect the owned memory target. Each surface command uses the normal
package invocation, so repeated actions retain the package's ordinary Lua state and preparation.
Results include `surfaceActions` with `surfaceId`, `commandAlias`, `runnableId` and `parameters`.
Assert the resulting memory or function-call evidence, then use `cleanup` for lifecycle disable.
This step checks command resolution and runtime behavior; it does not render HTML or exercise the
MessagePort transport. A frontend test or host inspection separately checks the control sends the
same object and uses the supplied SDK correctly.

### Expected failures, companion packages and step timings

A `toggle`, `action` or `surfaceCommand` step can assert that the production runnable rejects the request:

```json
{ "kind": "action", "widgetId": "example.add-currency/add-currency", "value": -5,
  "expectError": { "messageContains": "amount must be positive" } }
```

`expectError.messageContains` (1–500 characters) must occur, case-sensitively, in the step's own
failure message; the step then counts as passed and the case continues. A step that succeeds fails
the case with `test_expected_error_missing`; a different message fails with
`test_expected_error_mismatch`. Only the runnable's or control's own rejection can satisfy the
expectation. An invalid test, such as an unknown widget, still fails the case. `expectError` is
accepted on `toggle`, `action` and `surfaceCommand` steps, not on `lua`, `hotkey` or `cleanup` steps.

A step case can load other installed packages beside the package under test with case-level
`companionPackages`:

```json
{
  "id": "uses-shared-hotkeys", "kind": "integration", "runtime": "lua",
  "companionPackages": ["example.shared-hotkeys"],
  "steps": [
    { "kind": "toggle", "widgetId": "example.shared-hotkeys/enable", "enabled": true },
    { "kind": "toggle", "widgetId": "example.package/feature", "enabled": true },
    { "kind": "cleanup" }
  ]
}
```

List 1–16 unique package IDs; the package under test cannot be its own companion. Each companion is
captured with its dependency closure and loaded as a separate top-level package in its own script
context, as in the trainer. Companions are enabled in order before the first step, their widgets
can be driven by `toggle` and `action` steps, and `cleanup` disables the package under test, then the
companions in reverse order. Every context is destroyed when the case ends. `companionPackages` is
accepted only on step cases.

Each step case result contains `steps[]` with one entry per executed step: `index` (1-based),
`kind`, `status` (`passed` or `failed`; a matched `expectError` is `passed`), `durationMs`, and, when
present, `widgetId` and the step's `errorMessage`. Steps after the failing step are not listed.

Use named memory and these steps to keep the production resolver and invocation unchanged. Do not
add a scan-scope parameter, replace production addresses, or call a different function signature
just to make a fixture test pass. Direct `dofile` calls or `autoAssemble` of a production file can
check its implementation, but do not by themselves verify the player's command path. Step evidence
records the selected widget, runnable, parameters and cleanup; assertions still decide whether the
feature's effects match its source.

## External framework commands

A command case can run an existing unit or integration framework:

```json
{
  "id": "frontend-contract",
  "kind": "unit",
  "runtime": "command",
  "command": "node",
  "arguments": ["--test", "--test-reporter=tap", "tests/frontend.test.mjs"],
  "timeoutMs": 30000
}
```

The command runs in the disposable package directory with an argument vector; Studio does not
implicitly invoke a shell. Specify `powershell.exe`, `dotnet`, or another executable when needed.
Arguments and executable paths support `{packageRoot}`, `{scriptsRoot}`, and `{fixtureManifest}`.
The last placeholder is a JSON **context file**, also available in `HEXMOD_TEST_CONTEXT`; its
`fixture` field contains integration metadata. Required tools/dependencies must already exist or
be prepared explicitly. Exit zero passes; nonzero exit preserves the exit code and stdout/stderr.
Output is bounded to the last 16000 characters with an explicit truncation notice.
For Node's test runner, `--test-reporter=tap` keeps captured results readable without Unicode
status symbols. Use the existing prepared test dependencies rather than installing them per package.

## Results and limits

Studio and the assistant share the same run/results. Failures preserve code, message, file/line when
available, captured revision, duration and output. Imported-code failures navigate to that captured
production file. Dirty or revised editor buffers are preserved; stale locations are not installed.
A failed case does not suppress later cases. Timeout or Stop terminates its owned process tree,
including the fixture/command children. Worker startup errors are text failures, not runtime-install
dialogs. Shutdown cancels and waits for active tests before disposing workspace services.

The default `all` run requires both unit and integration cases. Missing coverage is `not_run`, with
overall `incomplete`; blocked/empty suites are never passing. A `partial` run covers only its
`caseIds` and never establishes the package result. A package with no pure logic declares
only integration cases and runs `run_package_tests(packageId, kind="integration")`. Hex Assistant
runs static validation and the suites that apply to the change, fixes failures and reports what was
not covered. Adequate assertions remain a review responsibility. Tests execute saved copies; Save's automatic static checks do not run these suites.

## Failure Rules

Treat these as failures, not empty successful results: no AOB match when a match is required, more
than one match for a unique pattern, unresolved address or pointer chain, missing dependency or
ambiguous symbol, unsupported runtime, invalid manifest, stale attachment, and assembly or memory
failure.

Never continue a write after a check the package performs (scan, pointer, expected bytes) has failed.

## Assertions that establish the feature contract

Import and exercise the same production operation that the runtime calls, not a copy of its logic.
Seed the fixture from the source's values (the original instruction bytes, the source's offsets),
not from constants copied out of the package under test. For an encoded branch or call, also check
the decoded destination. Inspect memory after a failure test: an exception alone does not show
whether anything was written.

Testing an address-accepting helper against fixture memory does not also test its production
resolver, package lifecycle or UI bindings. The engine can prepare a package before its first
query/action, so initial control reads must not apply a gameplay toggle, and both action IDs must
route to the intended operations.

Fixture tests cannot identify the running game build, and packages are not expected to. Record the
build a package was written or tested against in separate research/publication records; do not gate operations on a
version check. See [game versions](engine-essentials.md#game-versions).

## Safe Development Loop

```text
write or update package
  -> validate manifest
  -> attach to a controlled target
  -> enable
  -> test one action
  -> verify the result
  -> disable
  -> verify restoration
```
