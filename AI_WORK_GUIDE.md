# AI Work Guide

1. Read README.md and CHANGELOG.txt before changing this repository.
2. Target RimWorld 1.7 only for the patch assembly.
3. Do not replace or modify the upstream AdaptiveGlobalSettings.dll. Keep this feature in the separate LillyAdaptiveStorageAutoSelect.dll.
4. Use Build.bat or the project file with the RimWorld root Assembly-CSharp.dll and the Harmony 3.0 1.7 assembly. Do not add a UnityEngine.CoreModule.dll reference.
5. Keep the auto-select state per storage ThingDef. Never overwrite manual exclusions for item defs that were already present in a saved snapshot.
6. Update CHANGELOG.txt for each repository change and distinguish source changes from compiled or runtime-tested output.
