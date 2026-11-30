# Skippy Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/BoxuChan/Skippy> (remote `upstream`, branch `main`). Fork: `EnderWolf50/Skippy` (remote `origin`).
- Base: `4689fe803dc361b6e2bc70a937f9efe903dd924e` ("Bump Version", 2025-08-12). No tag. At this commit `Skippy/Skippy/Skippy.csproj` uses `Microsoft.NET.Sdk`, `net9.0-windows`, `DalamudPackager` 13.0.0, a vendored `Skippy/Lib/Dalamud/Dalamud.dll` (assembly version 13.0.0.1), and `AssemblyVersion` 1.2.2.6 in `Skippy/Skippy/Properties/AssemblyInfo.cs`.
- Evidence: the next upstream first-parent commit is `a1461a047429e021abf6d9688e6b96cdea9715de` ("Update 7.4 & API 14", 2025-12-20), whose first parent is the base. It moves the project to `Dalamud.NET.Sdk/14.0.1` and deletes the vendored Dalamud. Later upstream commits moved the project to `Skippy/Skippy.csproj` and to API 15.
- Reference compared: `cycleapple/Skippy` branch `api13-tw` (remote `reference`). Upstream rewrote its history, so the reference shares no commit with upstream. Its `61c7c4f` ("Bump Version") has the same tree as the base (`16c5940d`), and each of its four earlier commits has the same tree as its upstream counterpart. Its own commits are `e0a99f3` (version 1.2.2.6 to 1.2.2.8 only) and `4bad10c` (zh-TW command help, chat output and manifest text, version 1.2.2.9). Neither carries a Taiwan runtime fix, so nothing was ported.
- Submodules: none.

## Changes

- `Skippy/Skippy/Skippy.csproj`: the `Dalamud` reference resolves from `$(DalamudLibPath)`, which defaults to the vendored `..\Lib\Dalamud\`. Upstream hard-coded the vendored path, so a build ignored `DalamudLibPath` and could not compile against the Taiwan Dalamud. Without the property the build is unchanged.
- Traditional Chinese (Taiwan) interface localization: added `Skippy/Skippy/Loc.cs`, embedded `Skippy/Skippy/Localization/zh-TW.json` (3 catalog entries) in `Skippy/Skippy/Skippy.csproj`, recorded the string audit in `docs/zh-TW-inventory.tsv`, and wrapped `/sc` command help and chat roll output in `Skippy/Skippy/Skippy.cs` with `Loc.T`/`Loc.F` (active only when Dalamud's `UiLanguage == "tw"`, falling back to English otherwise). Hard-coded `description` and `punchline` in `Skippy/Skippy/Skippy.yaml`.

## Build and package

`$DALAMUD_HOME` (machine-local environment variable) points at the Taiwan Dalamud API 13 injector directory. Run from the repository root:

```bash
dotnet restore Skippy/Skippy/Skippy.csproj "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
dotnet build Skippy/Skippy/Skippy.csproj -c Release --no-restore "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
```

The project has no lock file, so restore runs without `--locked-mode`.

Last verified build: 2026-11-27, commit `a2ae236d4d6bfaa32f9976e3f631a5f98a88f74c` (the docs commit on top changes no source), compiled against the Taiwan `Dalamud.dll` 13.0.0.16:

- `DalamudApiLevel`: 13.
- `AssemblyVersion`: 1.2.2.6.
- Package: `Skippy/Skippy/bin/Release/net9.0-windows/Skippy/latest.zip`.
- `latest.zip` SHA-256: `d7c5c1d37262ca2392362830dc13206a0dc011bed6e122c75af465b8395310b9`.

## Runtime verification

Confirmed in game: none.

Mechanical check against the Taiwan `ffxiv_dx11.exe`, 2026-11-27:

- `75 ?? 48 8b 0d ?? ?? ?? ?? ba ?? 00 00 00 48 83 c1 10 e8 ?? ?? ?? ?? 83 78 ?? ?? 74` matches twice, at `.text+B5CB38` and `.text+19724B0`; both start with `75 39`.
- `74 18 8B D7 48 8D 0D` matches three times, at `.text+B5CB59`, `.text+CC8CDA` and `.text+19724D1`.
- The first match of each, which `ScanText` returns, sits 0x21 bytes apart in one function, and its original bytes equal the values `SetEnabled(false)` restores.

Pending in the Taiwan client:

- The plugin loads and logs `Cutscene Offset Found.`
- Cutscenes in Duty Roulette: Main Scenario are skipped while enabled.
- `/sc` toggles the skip and prints the roll in chat; disabling restores normal cutscene playback.
- With Dalamud language set to `tw`, check `/xlhelp` for `/sc` and run `/sc` to verify the command help and chat output display in Traditional Chinese; then switch Dalamud to English and verify `/sc` chat output reverts to English.

## Rebase policy

Do not fast-forward `api13` across the API 14 transition `a1461a0`; the base is its first parent, so no newer upstream revision stays on API 13. Review and cherry-pick later upstream fixes individually, only once their API 13 compatibility and their signatures against the Taiwan executable are shown.
