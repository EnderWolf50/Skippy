# Skippy Taiwan API 13 branch

`api13` keeps BoxuChan/Skippy at its last Dalamud API 13 revision for the Taiwan client (game 7.3), plus the changes in `docs/TW_API13_CHANGES.md`. Read that record before changing this branch.

## Invariants

- The plugin writes two NOPs over the first match of each signature in `Skippy/Skippy/Skippy.cs` and restores the hard-coded bytes `75 39` and `74 18` on disable. Both signatures match more than once in the Taiwan `ffxiv_dx11.exe`, so a changed signature must still land first on the cutscene check whose original bytes are those values.
