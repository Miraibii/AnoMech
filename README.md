# ![AnoMech](images/icon.png) AnoMech — Splatoon Compatibility Fork

> **Unofficial compatibility fork of [anomek/AnoMech](https://github.com/anomek/AnoMech)**
>
> Based on AnoMech 0.5.3.0 (Dalamud API 15). This fork changes only client-side
> territory synchronization and the order of the Kefka Says debuff events for Splatoon.
> Role assignments, bot movement, mechanic resolutions and networking remain unchanged.
> The original authors and contributors retain credit. This fork is not an official upstream release.

## Splatoon compatibility fix

- Synchronizes the underlying Dalamud `ClientState` service rather than the read-only plugin-scoped facade.
- Uses the territory property setter so territory-change subscribers, including Splatoon, receive the normal notification.
- Restores the original inn territory on leaving a simulation; existing firewall and zone-guard checks remain intact.
- Prevents synthetic territory notifications from changing AnoMech's own menu or real-zone bookkeeping.
- In 0.5.3.1, sends the first two Kefka Says Grand Cross debuff waves after the matching ActionEffect so Splatoon can associate them with the correct truth/lie cast. Original debuff expiry times and NPC movement are preserved.

No additional `ChangeTerritoryType.cs` workaround is required by this implementation. Disable that workaround before testing the fork.

**Validation:** A standalone regression check verified the scoped service unwrapping, territory entry/return, and both change notifications in 0.5.3.0. The 0.5.3.1 event ordering fix is based on the observed in-game event trace. Full in-game verification of the new fix remains pending.

## Install this fork with Dalamud

Add this custom plugin repository under `/xlsettings` → Experimental → Custom Plugin Repositories:

```text
https://raw.githubusercontent.com/Miraibii/AnoMech/main/pluginmaster.json
```

Disable or uninstall the upstream AnoMech before installing this fork. Both share the internal name `AnoMech`; installing over another repository may not select the patched build. The current fork version is `0.5.3.1`.

### Manual developer installation

1. Download [`dist/latest.zip`](dist/latest.zip) and extract all files to a dedicated folder.
2. In FFXIV, disable the existing AnoMech plugin before loading the fork (both use the same internal name).
3. Open `/xlsettings`, enable the experimental developer plugin configuration if needed, and add the extracted `AnoMech.dll` under **Dev Plugin Locations**.
4. Open `/anomech` from an inn and verify Splatoon detects the simulated duty; then leave the duty and verify the inn is restored.

## Build

Requirements: .NET 10 SDK and Dalamud API 15 assemblies installed at `%AppData%\XIVLauncher\addon\Hooks\dev` (or set `DALAMUD_HOME` to a matching SDK directory).

```powershell
dotnet build AnoMech/AnoMech.csproj -c Release
```

The release package is generated at `AnoMech/bin/Release/AnoMech/latest.zip`. The repository includes the prebuilt compatibility package in `dist/latest.zip` for convenience. For future builds, replace that archive with the newly generated release package.

GitHub Actions also includes a manually dispatched **Build plugin package** workflow, which uploads a ZIP artifact without requiring a personal access token. The standard build-and-test workflow is retained from upstream.

## License and modifications

The project remains licensed under the [GNU Affero General Public License](LICENSE.md), version 3 or later as specified by the upstream project metadata. See [CHANGELOG.md](CHANGELOG.md) for the compatibility patch and its validation.

---

## Original project overview

*Another FFXIV mechanics simulator*

---
 
Simulate FFXIV raid mechanics client-side for solo practice. Go to any Inn, open the plugin with `/anomech` and start practicing!

The original project credits [WorstAquaPlayer](https://github.com/WorstAquaPlayer) for stability improvements.

**WARNING!!!**

**You are cut off from server traffic while in the sim zone.** To keep the
fake zone stable, the plugin firewalls incoming packets from the server.  
While simulating:
  * Players joining or leaving your party will not appear in the party list
  until you leave the sim zone.
  * Ready checks will not pop.
 


## Upstream installation

For the original, unmodified plugin only: https://github.com/anomek/MyDalamudPlugins. For this fork, use the installation instructions above.

## Beta: Advanced Simulation Resolution

The simulator now includes a beta feature that properly resolves most skills, triggers, and gauges during simulation.
As this feature is still in beta, some edge cases and less common interactions may not yet resolve correctly.


## Currently implemented 
All using default NA pf strats unless noted otherwise:
- Dancing Mad (Ultimate)
    - P1 Tele-trouncing _by [Evernow](https://github.com/Evernow)_
    - P2 Forsaken
      - NA
        - [Kroxy-Rinon 341 (Center/N Stacks) melee adjust](https://raidplan.io/plan/UATE__aDcw1-bgVv)
        - [South Adjust 341](https://raidplan.io/plan/uq7zdjvuu7uuw8fj)
        - diamond markers or week one positions
      - EU _by [Wydox](https://github.com/Wydox)_
        - [\[LPDU\] Buddies](https://raidplan.io/plan/142oXOZpPc_jh3dd)
        - [\[Old\] p3Z Buddy Meow](https://raidplan.io/plan/lZWqxfxvyhF9sp3Z)
        - [\[Old\] zP6 South adjust](https://raidplan.io/plan/rtc1FcuZFMuyBzP6)
      - JP _by [altair9x](https://github.com/altair9x)_
        - [Yan](https://yan-flash.com/ultimate/yosei-ranbu#ult-phase-2)
    - P3 Limit Cut _by [Evernow](https://github.com/Evernow)_
    - P3 Black Hole _old bh (single tethers, n/s stomps)_
      - D>S>A
      - S>D>A _by [Evernow](https://github.com/Evernow)_
    - P4 Kefka Says
      - kefkabin
      - kefkabin, gazes: supports N / DPS S _by [Evernow](https://github.com/Evernow)_
    - P5 Flood _by [Evernow](https://github.com/Evernow)_
    - P5 Exaflares _by [Wydox](https://github.com/Wydox)_
    - P5 Celestriad _by [RoarkGit](https://github.com/RoarkGit)_
    - P5 Forsaken Null _no ai or damage_
- Futures Rewritten (Ultimate) _by [grayparser](https://github.com/grayparser)_
    - P2 Diamond Dust 
    - P2 Light Rampant
    - P3 Ultimate Relativity
    - P3 Apocalypse 
    - P4 Darklit Dragonsong
      - NA
      - NA, you take Somber Dance
    - P4 Crystallize Time 
    - P5 Fulgent Blade
    - P5 Paradise Regained 
- The Omega Protocol (Ultimate)
    - P2 Party Synergy
      - NA pf
      - LPDU _by [Quantumlyy](https://github.com/Quantumlyy)_
    - P5 Delta
      - NA pf
      - Tuufless (Elemental) _by [AppleCronch](https://github.com/AppleCronch)_
    - P5 Sigma
      - NA pf
      - Tuufless (Elemental) _by [AppleCronch](https://github.com/AppleCronch)_
    - P5 Omega
    - P6 Exasquares / Wave Cannon 2
- The Weapon's Refrain (Ultimate)
    - P3 Titan Gaols _by [Asunnya](https://github.com/Asunnya)_
    - Ultimate Predation _by [WorstAquaPlayer](https://github.com/WorstAquaPlayer)_
    - Ultimate Annihilation _by [Asunnya](https://github.com/Asunnya)_
    - Ultimate Suppression _by [WorstAquaPlayer](https://github.com/WorstAquaPlayer)_
- The Unending Coil of Bahamut (Ultimate) _by [RoarkGit](https://github.com/RoarkGit)_
    - Exaflares

## Details

* Spawns fake party members and boss NPCs into the live game client
* Drives their positions, cast bars, tethers, and VFX so mechanics play out visually
* Your fake party members are full fledged bots that will do mechanics.  
  Some scanarios also have solo mode where you can practice without disctractions.


## How to help
1. Please provide feedback and report any issues in scenarios: bad timing, damage, config not working at it supposed
2. Bot AI currently only covers strategies from my region. Adding strategies for other regions requires little coding.
   Feel free to create pull request or contact me.
3. Adding new scenario is more involved. `tools/parser.py` generates a baseline scenario from a log, which still
   needs randomization, mechanic-failure logic and bot AI added by hand.
4. Plugin-development or reverse-engineering help, and improvement ideas, are also welcome.


## Known issues
* Visuals should closely match retail, but damage snapshot timings are best guesses
* In scenarios for Top Omega Protocol (Ultimate):
  * Tether distance threshold are very rough estimations
* Not all skills will resolve properly

#  Acknowledgments

Thanks for contributors:
* [WorstAquaPlayer](https://github.com/WorstAquaPlayer) - rewriting core & fixing crashes, extra scenarios
* [Wydox](https://github.com/Wydox) - core improvements, extra scenarios and strategies
* [Evernow](https://github.com/Evernow) - multiplayer (WIP), core improvements, extra scenarions and strategies
* [RoarkGit](https://github.com/RoarkGit) - win streaks, extra scenarios
* [grayparser](https://github.com/grayparser) - core improvements, extra scenarios
* [altair9x](https://github.com/altair9x) - extra strategies
* [Quantumlyy](https://github.com/Quantumlyy) - extra strategies
* [Linqx](https://github.com/Linqx) - success/failure checkmarks
* [AppleCronch](https://github.com/AppleCronch) - extra strategies

AnoMech leans heavily on the work of other Dalamud plugins. Huge thanks to their authors!  
Without them, the following would not be possible:

AnoMech's zone changes are built on **Hyperborea**, which served as the baseline for loading a solo duty arena.                                                                                                                                                                                   
[Evernow](https://github.com/Evernow) has since improved that code and made it safer to use.                                                                                                                                                                                                      

**FFXIV-RaidsRewritten** and **bossmod** were the initial inspiration for the project, though neither is part of the                                                                                                                                                                              
codebase anymore.
