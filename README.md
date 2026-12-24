# Ground Penetrating Radar (GPR) — Dirt Town

Know what's beneath your bucket.

## Download

**[Download Ground Penetrating Radar 0.0.6.19 Beta (ZIP)](https://github.com/Timah81/Geology-Dirt-Town/raw/refs/heads/main/Ground_Penetrating_Radar_0.0.6.19_BETA.zip)**

Install a compatible mod loader separately, then extract the ZIP into the game directory. In Steam, right-click the game, select Manage, then Browse local files. Extract into that game folder so the mod lands in `mods/geology_probe` (not `mods/mods/geology_probe`).

GPR adds a subsurface overlay to the excavator's existing GPS/grade-control display. Green shows estimated outlines of buried rocks; gray indicates candidate hard ground. It does not alter terrain, machine physics, saves or material prices, and it does not identify minerals or their value.

## Recommended for Going to the Sun Road MT

GPR makes it easier to plan cuts and find buried obstacles before committing to a dig. It is optional; the map can be played without it.

[Going to the Sun Road MT — Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3859540568)

## Compatibility

Target game build: `8bc760ee0dcf` (Steam build 27535554).

Supported loader versions are 4.0.6, 4.0.7, 4.0.8, 4.1.0, 4.1.1, 4.1.2, 4.1.3 and 4.1.4. Install a compatible loader separately. Cab Screen is optional.

- [Community Loader](https://github.com/Fabinext/DirtTownCommunityLoader/releases)
- [Original Mod Loader](https://github.com/veilednet/DirtTownModLoader/releases)

## Release status

0.0.6.19 is the current author-tested beta. This compatibility-only update adds Mod Loader 4.1.3 and 4.1.4 on the same game build. Portable regression tests and the Windows x64 build passed, and the author confirmed that the mod works again in-game. The .17 rock-shape continuity and gray hard-ground rendering are unchanged. Newly created or unsupported shapes may be briefly absent or omitted. Independent antivirus clearance has not been established.

ZIP SHA-256: `cdac341afc20c8579bddc189b7d1b3fb2cc81f4396be7662c8c2b1e5b33ed7c6`.

Previous GPR packages have received antivirus detections, including the .17 ZIP (5/68) and DLL (6/69) in VirusTotal reports. This .19 build has not received independent antivirus clearance. This is an unresolved warning; a native mod uses in-process memory reads and loader-provided hooks, but neither the intended behavior nor a source review alone establishes that a binary is safe. Do not disable antivirus or ignore warnings.

Previous beta: [0.0.6.18 ZIP](https://github.com/Timah81/Geology-Dirt-Town/raw/refs/heads/main/Ground_Penetrating_Radar_0.0.6.18_BETA.zip) (for its supported loader versions only).

## Installation

1. Close Dirt Town.
2. Install the supported loader using its documentation.
3. Back up and remove any older `mods/geology_probe` folder.
4. Extract the GPR beta ZIP into the game directory beside the game executable, retaining its folder structure.
5. Enter an excavator and open its existing GPS/grade-control display.

Source ZIPs are not installable release packages. Check the exact version, SHA-256 and release notes before use. Remove the mod folder with the game closed to uninstall.

## Limitations

The overlay is an estimate, not a guarantee that the ground is clear. It is tied to the supported game build and may stop working after game updates. It can omit unknown or stale terrain, moving rocks and unsupported geometry. Use a backup save for testing.

Created by Tim with AI assistance. Loader credits: veilednet and the Community Loader maintainers. This unofficial mod is not affiliated with Dirt Town's developers. License and redistribution terms are pending author review.
