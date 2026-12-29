# Changelog

## 0.5.3.1 - Kefka Says Splatoon compatibility (2026-12-29)

- Apply the two Grand Cross debuff waves after their corresponding ActionEffect, instead of ahead of it. Splatoon can now correlate truth/lie with the correct cast rather than the previous cast.
- Attribute those displayed statuses to Neo Exdeath while keeping the same status identities and nominal expirations. Stack/spread, acceleration bomb and gaze assignments, bot AI and damage logic are unchanged.
- Added a headless packet-order regression test with both truth/lie orderings. Full live validation is still required.

## 0.5.3.0 — unofficial Splatoon compatibility patch (2026-12-22)

Based on the original AnoMech 0.5.3.0 source snapshot from https://github.com/anomek/AnoMech.

### Modified source

- `AnoMech/Core/Native/Implementations/ZoneControl.cs`: resolve the plugin-scoped ClientState service, invoke its typed territory setter, verify the reported territory, and track synthetic territory notifications.
- `AnoMech/Plugin.cs`: ignore simulator-generated territory notifications in AnoMech's own real-zone/menu handler to preserve its existing UI behaviour.
- `AnoMech/Windows/MainWindow.cs`: suppress the inn-only location hint during an active simulation, since external plugins now see the simulated territory.

No scenario AI, melee movement, damage, raid timings, multiplayer protocol, or firewall checks have been modified.

### Build and distribution

- Plugin package compiled locally against Dalamud API 15; zero compiler errors and warnings.
- A standalone regression test verified the enter/return property setter and notification path using a scoped-service test double. This is not a full in-game test.
- The local build used the matching installed NAudio and NVorbis assemblies because NuGet downloads were unavailable. The original source project retains its standard NuGet package references.
- Live verification with Splatoon and UMAD P4 Kefka Says is still required.
- The original AGPL license, copyright and contributor acknowledgments are preserved.
