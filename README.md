# Adaptive Storage - Global Settings: Auto-select all patch

This patch adds an **Auto-select all** checkbox above the per-building **Storage defaults** item filter.

## Behaviour

- The option is stored independently for each storage building definition.
- Enabling it performs the same initial selection as the vanilla Allow all action.
- After ASGS has reapplied saved storage settings and after a definition reload, the patch compares the current storable ThingDef names with the last saved snapshot.
- Only definitions that are new since that snapshot are added to the filter. Existing manual exclusions are preserved.
- Removed definitions disappear from the current snapshot. If the same definition is introduced again later, it is treated as new and selected.
- While editing a building, newly introduced definitions are added to the working filter. The snapshot is committed only when the building settings are applied; cancelling the editor does not consume the new definitions.
- The global building filter and unrelated RimWorld filter windows are not modified.

The original AdaptiveGlobalSettings.dll is not replaced. The patch is loaded as a separate Harmony assembly alongside it. The add-on assembly is placed in the 1.7 load folder; the original upstream mod remains available for its 1.6 and 1.7 versions, but this added feature is for RimWorld 1.7.

## Build

Run Build.bat from the mod root. By default, it expects this repository under RimWorld\Mods and uses:

- Assembly-CSharp.dll from the RimWorld installation root.
- Harmony 3.0 from workshop\content\294100\2009463077\1.7\Assemblies\0Harmony.dll.

Override either path with environment variables before running the batch file:

- RIMWORLD_DIR: RimWorld installation directory.
- HARMONY_DLL: full path to 0Harmony.dll.

The project intentionally does not reference UnityEngine.CoreModule.dll; it accesses the filter drawer Rect and checkbox API through reflection.

## Attribution

Original mod and original implementation: NuanKi. This repository adds the RimWorldLilly patch assembly. The upstream repository does not declare a license, so this patch does not claim or change the upstream license.
