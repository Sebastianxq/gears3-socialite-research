# Gears of War 3 Socialite on Xbox 360

**Status as of November 13, 2026.** I found no reproducible route to Socialite that meets the TrueAchievements (TA) Cheat Policy on a stock Xbox 360, for either a fresh account or one at 29/30. The disc and Title Update 1 (TU1) can give credit in Local Versus when an event is already configured. Their shipped defaults leave that setting unset. Title Update 2 (TU2) adds a playlist requirement. [TA Cheat Policy](https://www.trueachievements.com/help/cheatpolicy) · [Socialite achievement listing](https://www.trueachievements.com/a153478/socialite-achievement)

## Horde Command Pack and the November 2011 glitch

The pack leaves the War Supporter event setting empty on a clean offline launch under the disc and matching TU1. I inspected the archived Xbox 360 package for title `4D5308AB`, which contains 19 files. The four INI files add Horde fortification awards and upgrades, maps, characters, weapon skins and the Horde builder menu. The other files are 14 localizations and Xbox title metadata. The pack adds no executable or game script package. [Xbox release announcement](https://news.xbox.com/en-us/2011/11/01/gears-of-war-3-command-pack/) · [Xbox 360 content catalog](https://dbox.tools/titles/xbox360/4D5308AB/)

| File | Relevant finding |
| --- | --- |
| `Xbox360-GearGame.ini` | Adds Azura, Rustlung and Blood Drive to the map cycle and marks them purchased. It also enables three characters and adds skin providers. It has no `GearProfileSettings` section or `EventWeaponSkinAwardName` value. |
| `GearAward.ini` | Appends five fortification awards and raises spending caps for decoys, sentries and Silverbacks. No War Supporter threshold, numbered event ribbon or event counter appears there. |
| `GearPawnMP.ini` and `Xbox360-GearUI.ini` | Change the fortification upgrade mapping and builder menu. The sole `ClearArray` directive clears the fortification upgrade map. |
| `GearGame.*` localization and `spa.bin` | The localizations supply DLC labels. `spa.bin` includes Socialite's existing achievement record 50 and the DLC achievements 51–55. Its embedded Xbox submission XML defines the `PlaylistId` property for matchmaking metadata. No active playlist value, event configuration or award trigger appears there. |

The disc front end supplies a possible explanation for the historical reports. `UIScene_FrontEnd.DLCEnumerationFinished` at `0x124BE8A` calls `DownloadPlaylistsAndPopulation` at `0x124B7F3`. The latter requests playlist data when a player is signed in online. The pack launched on November 1 and *Can You Dig It?* began on November 4. Going back through the menu during that event could therefore load event data at the same time a player first saw the DLC. The 2011 guide required Xbox Live and another player reported the glitch without the pack or Season Pass. These are contemporary reports and the download sequence is visible in the code. The actual 2011 server payload is still missing. [2011 event announcement](https://www.trueachievements.com/n6235/this-weeks-gears-3-weekend-event-detailed) · [Original glitch guide](https://www.xboxachievements.com/forum/topic/308284-guide-war-supporter-onyx-medal-glitch/) · [Report without the DLC](https://www.xboxachievements.com/forum/topic/308284-guide-war-supporter-onyx-medal-glitch/page/5/)

I also checked routine award and stat initialization. The base game restores persistent stats by their stored IDs at `0x101AF78`. The menu's award cache rebuild at `0xC25D17` reads the earned counts. Neither operation supplies the event name. Even a missing or reset ribbon count cannot give a credit while the early match-end code sees `None`. The DLC therefore supplies no identified route from either 0/30 or 29/30. Playing on Azura or selecting a Horde upgrade does not satisfy the missing condition. I did not run a stock-console test.

The sample is a 1,429,504-byte archived STFS package with SHA-256 `58e57e334e52e8516bdf864e757e5089aa040dc3b0a502296cc942f318421891`. Its computed metadata SHA-1 `a88137aa80ac7cc1560e7f1e820c090c21509a83` matches the content ID in Microsoft's CDN filename. The metadata hash commits to the top hash table, and I checked the hash chain through all 335 data blocks. The archived outer header failed retail signature verification. The catalog match and verified hash chain identify the payload inspected here. The wrapper's retail validity was not verified. [Content catalog](https://dbox.tools/titles/xbox360/4D5308AB/) · [STFS verification reference](https://github.com/emoose/xbox-reversing/blob/master/stfschk/README.md)

## Independent review of controller and settings routes

**Review added November 13, 2026.** The earlier conclusion is supported as a statement about the methods found so far. It is not a proof that a new input-triggered exploit is impossible. This review independently decoded the uploaded base-disc `GearGame.xxx` and `Coalesced_INT.bin`, then inspected the counter path, input handlers, options data and relevant callers. It did not repeat the six title-update comparisons or perform a retail-console unlock test. The update-specific findings below remain the earlier static findings.

Three qualifications matter when reading the earlier analysis.

- The 2011 glitch did **not necessarily require playing the public event playlist first**. A contemporary TA solution explicitly describes going from the title screen to Local Execution without doing that. The base-disc front end attempts a playlist download when a player is signed in online, so the menu alone could load event configuration. That is a code-supported explanation, not a recovered recording of the 2011 server response. [Contemporary TA solution](https://www.trueachievements.com/a153478/socialite-achievement/hidden-solutions)
- Continued credit after a console restart does not by itself prove a persistent offline event cache. One contemporary player reported restarting and still receiving credit. The report does not establish an offline restart without another download. The earlier statement is specifically that no disk reload was found in the two traced downloaders, not that every possible cache or DLC path was excluded. [Contemporary player report](https://gamefaqs.gamespot.com/boards/991468-gears-of-war-3/60880489)
- A false `AllowCheats` return does **not by itself prove that every engine console or debug entry point is inaccessible**. It establishes the game's normal cheat-permission result. The command's presence, its dispatch path, and whether the retail input system exposes that path are separate questions.

### What the input and settings audit found

| Candidate | Direct finding in the supplied base-disc files | Assessment |
| --- | --- | --- |
| Controller layouts, stick and trigger swaps | `GearPC.UpdateControlScheme` reads profile setting 51 and selects alternate controls. `UpdateControllerConfig` and its worker choose fixed movement, aiming, firing and related binding strings. | No arbitrary command entry and no write to the event name or counter were found in these paths. |
| Sensitivity, audio, display and other options | The default options object contains 9 category records and 25 option entries. They reference predefined profile-setting IDs and callbacks. The list-population and reset handlers use those menu definitions. | The active event name and the persistent event counter are not exposed by this options table. This does not exclude an undiscovered native or UI bug. |
| Start, Back and menu combinations | The inspected `GearPlayerInput` handlers route Start to pause and Back to scoreboard, training-bot toggling and cinematic skipping. Front-end, pause and options filters route buttons to their ordinary menu actions. | No secret sequence or route to award Socialite was found in these handlers. This is not an exhaustive analysis of every native input path or Flash movie. |
| Match settings, maps and dates | The event portion of base-disc `ClientStatGameEnded` checks the configured event name and award history before adding `SpecialEventsPlayedMP`. It has no map, calendar-date, bot-difficulty or controller-layout predicate. | These settings do not satisfy the missing event-name condition. This is why reproducing only the old menu sequence is insufficient with default configuration. |
| Generic stat-writing functions | `GearPC.ModifyStat` and `ClientModifyStat` exist, but neither is marked as a console `exec` function. The inspected stock RPC call sites supply fixed stat names or names assembled from game-defined prefixes and suffixes. | Their existence is not an input-accessible method for selecting `SpecialEventsPlayedMP`. |
| Developer console leftovers | The shipped INI contains `ConsoleClassName=Engine.Console`, `ConsoleKey=Tilde`, `TypeKey=Tab` and development bindings. `GearGame.AllowCheats` returns false. `GiveAchievementUnlocks` affects older-game/campaign rewards and does not award Socialite. | There is a concrete residual input configuration to investigate, but no verified working console entry point on retail Xbox 360. The PC recompilation's `Back + Start` menu is a feature of that port and provides no evidence of a retail-console shortcut. [Recompilation documentation](https://github.com/Flippage/gears-of-war-3-recomp#settings) |
| Input-triggered arbitrary code execution | No memory corruption, arbitrary-write primitive or input-controlled path to the relevant stat was demonstrated. | Technically conceivable, with no identified exploit to implement. A collection of button presses cannot be promoted to a method without showing the bug, controllable state change and achievement result. |

The event property is a **name-valued configuration field**, not a user-facing on/off toggle. Its serialized property flags include `CPF_Config` (`0x4000`). The original default profile-settings object does not override it, and the shipped INI does not assign it. In the audited scripts, references to this field occur in the match-end reads. The direct `SpecialEventsPlayedMP` increment is there too. This narrows the task to finding a stock route that supplies the event name, bypasses that conditional, or reaches the counter/award through another bug. No such input route was found.

The normal options mechanism does change runtime values and saves preferences. That observation alone does not provide control over unrelated configuration fields or persistent stat IDs. Similarly, changing a playlist ID would not remove the separate event-name requirement.

### Remaining practical tests and limits

1. **Retail console exposure check.** On an unmodified Xbox 360, a USB keyboard test of the shipped tilde and Tab bindings at the menu and in a local game could determine whether a console surface is exposed on that exact build. This is an unverified diagnostic, not an unlock method. No console-opening result or working Socialite command has been demonstrated. A negative result supplies no reason to keep trying random controller combinations. `AllowCheats=false` alone does not settle this test.
2. **Horde Command Pack and early-build state.** The package audit above found no event setting or counter change. A physical test would check the prediction of zero new credits after a clean offline launch with the official DLC already installed.
3. **Native/UI exploit research.** A broader input audit would require the relevant engine/startup and menu resources plus runtime observation. Finding a crash would still not demonstrate control of the event counter. No physical-console runtime test was possible in this review.

TA explicitly permits in-game glitches, automated input and consoles available by default, but input-only does not automatically mean compliant. Its policy expressly prohibits transferring another profile's save or statistics, even through the Second Profile Glitch. It also prohibits unofficial achievement servers and game-file manipulation. An input-only logic glitch that stays within the permitted categories remains a legitimate research target under the user's TA constraint. No newly discovered technique has been submitted to TA for a ruling. [TA Cheat Policy](https://www.trueachievements.com/help/cheatpolicy)

### Additional reproduction anchors

These are byte offsets in the decoded base-disc package, not Xbox runtime addresses or patch instructions.

| Item inspected | Offset |
| --- | --- |
| `GearProfileSettings.GetControlScheme` | `0xAFCC80` |
| `GearPC.UpdateControlScheme` | `0xCE86F3` |
| `GearPC.UpdateControllerConfig` | `0xCE8762` |
| `GearPC.UpdateControllerSettings_Worker` | `0xCE8C91` |
| `GearPC.ModifyStat` | `0xD06696` |
| `GearPlayerInput.HandleButtonInput_Start` | `0xF58FCF` |
| `GearPlayerInput.HandleButtonInput_Back` | `0xF59074` |
| `UIScene_FrontEnd.FilterButtonInput` | `0x123D1D2` |
| `UIScene_Pause.FilterButtonInput` | `0x1259423` |
| `UIScene_Options.FilterButtonInput` | `0x1264B94` |
| `UIScene_Options.OnConfirm_ResetDefaults` | `0x1267E9F` |

## What the code does

The uploaded `default.xex` is the retail World disc build, version `0.0.0.11`, title ID `4D5308AB`, media ID `58122AD6`. `Coalesced_INT.bin` defines the War Supporter medal thresholds of 5, 10, 20 and 30 against `SpecialEventsPlayedMP`. `GearGame.xxx` maps that persistent stat to ID 642. When the stat reaches 30, the medal listener awards `WarSupport_4`, and `GearAwardManager.AwardEarned` requests Socialite, achievement 50 (`0x32`). The native routine passes the local player slot and achievement ID to `XUserWriteAchievements`. [Flippage's build reference](https://github.com/Flippage/gears-of-war-3-recomp) · [TrueAchievements medal guide](https://www.trueachievements.com/game/Gears-of-War-3/walkthrough/7)

| Build | When the match-end code adds an event credit |
| --- | --- |
| Original disc | At the end of a completed Versus match, `EventWeaponSkinAwardName` must be set and `HasEarnedAwardByName` must return false. The game requests the ribbon, then increments the event counter. |
| TU1 | The same conditions apply. The game increments the counter first, then requests the ribbon. |
| TU2 and TU3 | The match also needs a positive replicated `PlaylistId`. The named award and its stat object must exist, and the award count must be zero. |
| TU4 through TU6 | The same conditions apply in Versus and after a win in Horde or Beast. |

On the disc and TU1, `HasEarnedAwardByName` looks up a stat by name and gets zero when the stat is missing. A ribbon with no corresponding award object fails to record, while `SpecialEventsPlayedMP` still increments. That gives the early versions a repeat-credit path if a configuration names a ribbon that the game cannot record. TU2 blocks that case by requiring the award and its stat object. TU2's `ClearEventAwards` clears the bits for unviewed award notifications. The persistent award count used by the match-end check is a separate value.

## Why a clean offline launch stays at the same count

`EventWeaponSkinAwardName` is a config property on `GearProfileSettings`. The original class defaults and English `Xbox360-GearGame.ini` leave it at `None`. So do the TU1, TU2 and TU6 defaults and INI overlays. The only direct references to the property I found in the original `GearGame` scripts and those overlays are reads in `ClientStatGameEnded`. The disc's `GearAwardManager` defaults define the War Supporter medal. They contain no numbered event ribbons. TU6 registers `Event1` and leaves the active-award setting unset.

The shipped calendar contains welcome text. The game lists `GearCalendar.ini` and `GearAward.ini` among its downloadable files. The calendar uses dates and event text for display. The match-end code reads the configured award name. The disc points its title-file downloader at Epic's MCP service. Epic described using that service to push data to Xbox clients independently of title updates. The exact 2011 event payload was unavailable for this analysis. [Epic's Gears 3 technical presentation](https://cdn2.unrealengine.com/Resources/files/Gears3_Beta_Talk-492591707.pdf) · [UE3 INI and localization patcher reference](https://wiki.beyondunreal.com/UE3:IniLocPatcher_(UDK))

## Can the disc recover an event locally?

`UIScene_FrontEnd.DownloadPlaylistsAndPopulation` starts the playlist download when an online player is signed in. The native playlist manager builds a title-file request list that includes the game playlist and game configuration. `Engine.IniLocPatcher` also lists `GearAward.ini`, `GearCalendar.ini` and other files in the disc configuration. Its native `ProcessIniLocFile` takes the received byte array, merges its text into the configuration in memory, and reloads affected objects. The disc does contain an `AwardName=Event1` reference under `RetroLancerBulletstorm`. That is a weapon skin requirement. It neither defines a ribbon nor sets `EventWeaponSkinAwardName`.

**Reboot and USB cache.** In the disc executable, both the Epic MCP downloader and the Xbox title-storage fallback keep downloaded bytes in arrays owned by the running game. The MCP read function reuses a completed entry from that array or starts a network fetch. I found no code in either traced read path that reloads a previous event file from the hard drive or USB. This is consistent with the November 2011 report of continued Local Versus credit in the same session. It gives no basis for expecting that credit after a reboot or after copying a title update to USB.

The retail client locates official title files through Xbox service discovery. An unofficial server used to unlock achievements would fall outside the TrueAchievements policy. [Epic's technical presentation](https://cdn2.unrealengine.com/Resources/files/Gears3_Beta_Talk-492591707.pdf) · [TA Cheat Policy](https://www.trueachievements.com/help/cheatpolicy)

**Built-in commands.** The disc's base `GearGame.AllowCheats` returns false. The script named `GearCheatManager.GiveAchievementUnlocks` sets legacy and campaign reward conditions. It does not set the event counter or request Socialite.

The most useful check if a service or event returns is whether a clean launch loads an event and a completed match awards one new ribbon. A fresh profile would still need 30 credits unless the server also supplies the catch-up. A profile at 29/30 needs one credit, subject to the award check in the table above. A dated console trace or an authentic title-file payload would provide evidence for testing the 2011 path today. I did not perform a hardware unlock test.

## What that means for 29/30

- **The November 2011 glitch.** Players reported repeat credit in Local Warzone, Execution and other Versus modes during *Can You Dig It?*. One had played the live event before switching to Local Versus. Another reported continued credit after the event ended while the session stayed open. Some reports used Azura and attributed the glitch to the Horde Command Pack. Another player reproduced it without the pack. The disc and TU1 match-end checks have no Azura, DLC or date predicate. The reports fit an event that was already loaded, although they do not establish why its ribbon count failed to advance. TU1 was archived in September and TU2 rolled out on November 16. [Event announcement](https://www.trueachievements.com/n6235/this-weeks-gears-3-weekend-event-detailed) · [GameFAQs reports](https://gamefaqs.gamespot.com/boards/991468-gears-of-war-3/60880489) · [XboxAchievements reports](https://www.xboxachievements.com/forum/topic/308284-guide-war-supporter-onyx-medal-glitch/page/5/) · [TU1 archive](https://digiex.net/threads/gears-of-war-3-xbox-360-title-update-1-download-title-id-4d5308ab.9364/) · [TU2 release notes](https://www.xboxachievements.com/forum/topic/310687-gears-of-war-3-title-update-2-release-notes/)
- **The catch-up to 29/30.** TU6 calls `GearMenuPC.ApplyStatFixups` after playlist initialization. Outside split-screen it raises any stat named in `ProfileSettings.StatFixups` to its configured minimum when the current value is lower. That is a candidate mechanism for the catch-up. The six title updates contain no War Supporter minimum and their English calendar overlays contain fallback text. The server-side 29/30 configuration was unavailable for this analysis.
- **The last credit.** On the disc or TU1, one completed Local Versus match would be enough at 29/30 if the event setting were populated and the award check passed. Under TU2–TU6, a match must also satisfy the playlist and registered-ribbon checks. The title updates, clock and maps supply no known way to populate the event setting. The Horde Command Pack contents also leave it unset.
- **The June 2023 restoration.** The Coalition restored the 29/30 catch-up and a qualifying event in June 2023. One player reported an unlock on Xbox 360 on June 15, then missing playlist options and a 29/30 display on July 23. The route appears unavailable again. A player reported in October 2026 that a match failed to unlock Socialite at 29/30. They also saw two unlocks listed that day, with no method given. TrueAchievements currently flags Socialite as Discontinued. [June 2023 restoration](https://www.trueachievements.com/n54192/gears-of-war-3-judgment-achievement-fix) · [July 2023 report](https://www.trueachievements.com/forum/viewthread.aspx?page=2&tid=1475950) · [October 2026 report](https://www.trueachievements.com/forum/viewthread.aspx?tid=1530060) · [Current achievement listing](https://www.trueachievements.com/a153478/socialite-achievement)

## Checking the old-title-update theory

A 2025 TA thread proposes an offline unlock using a supposed November 4, 2011 title update. November 4 is the documented start of the *Can You Dig It?* weekend. The matching TU1 was already archived in September, and TU2 was announced November 16. I found no separate November 4 executable update. The matching TU1 executable delta identifies version `0.0.1.11` and matches the uploaded disc by signature digest. TU1 retains the Local Versus credit path and ships without an active event name. [2025 TA thread](https://www.trueachievements.com/forum/viewthread.aspx?tid=1641091) · [Event announcement](https://www.trueachievements.com/n6235/this-weeks-gears-3-weekend-event-detailed) · [TU1 archive](https://digiex.net/threads/gears-of-war-3-xbox-360-title-update-1-download-title-id-4d5308ab.9364/) · [Contemporary TU2 release notes](https://www.neowin.net/forum/topic/1017826-gears-of-war-3/page/12/)

The TU1 archive lists eight media IDs. Six have identical gameplay script overlays, including `58122AD6` from the uploaded disc. The other two, `4C93A17D` and `5B8483B7`, report TU1 for their own executables, but all 100 extracted files apart from `default.xexp` are byte-identical to the matching World disc TU6, including its stricter match-end check. That comparison covers the contents of the archive. The Horde Command Pack was inspected separately. [TU1 archive](https://digiex.net/threads/gears-of-war-3-xbox-360-title-update-1-download-title-id-4d5308ab.9364/) · [TU6 archive](https://digiex.net/threads/gears-of-war-3-xbox-360-title-update-6-download-title-id-4d5308ab.17992/)

## What an official fix could restore

Title Update 6 runs a publisher-configurable stat reconciliation step after playlist initialization. The inspected updates contain no War Supporter minimum. The June 2023 restoration combined catch-up progress with a qualifying official event. A new event ribbon could also reach players who received an earlier event ribbon and remain at 29/30. [2023 restoration](https://www.trueachievements.com/n54192/gears-of-war-3-judgment-achievement-fix)

## Reproducing the static findings

All six title-update packages were matched to the uploaded executable. I checked each executable delta against the disc executable's signature digest and verified the linked patch-block hashes. I decoded the Xbox LZX-compressed disc package and the UnrealScript overlays, then resolved overlay references using the original package tables and each overlay's additions. The decoded disc package is 86,443,270 bytes with 54,434 names and 123,176 exports. Script locations below are byte offsets in the decoded package or overlay. Native locations are virtual addresses in the decrypted disc image. [COGBox decompression and package tools](https://github.com/KiltedKernel/COGBox-trilogy/tree/357dcd33ce0e2814ae364ec2684a8bb66aa93ba5/tools)

| Evidence | Location |
| --- | --- |
| Socialite achievement record | `0x83473072` |
| Native call into `XUserWriteAchievements` | `0x8298B0CC` |
| Disc `DownloadPlaylistsAndPopulation` and completion callback | `0x124B7F3`, `0x124BA0E` |
| Native playlist title-file name construction | `0x82905040` |
| MCP title-file read, response copy, and read back | `0x82908198`, `0x829080F0`, `0x829084E8` |
| Xbox title-storage read and in-memory read back | `0x8298FAC0`, `0x8298FC40` |
| `IniLocPatcher.ProcessIniLocFile` implementation and configuration merge call | `0x82874540`, `0x82874770` |
| Xbox Live host resolution and service address conversion call | `0x82991AC0`, `0x829700B4` |
| Disc `GearGame.AllowCheats` and `GiveAchievementUnlocks` exports | `0xD4506D`, `0xC961B9` |
| Disc `GearProfileSettings.EventWeaponSkinAwardName` property | `0xAF9B82` |
| Disc `Default__GearProfileSettings` export | `0xB0539C` |
| Disc `ClientStatGameEnded` event-name check | `0xD152D9` |
| Disc `ClientStatGameEnded` event-counter increment | `0xD1534E` |
| Disc `AwardEarned` call that requests ID 50 | `0xC267FE` |
| TU1 `ClientStatGameEnded` | `0x5B0E1` |
| TU2 and TU3 `ClientStatGameEnded` | `0x11A608` |
| TU4 and TU5 `ClientStatGameEnded` | `0x15366A` |
| TU6 `ClientStatGameEnded` | `0x164E96` |
| TU6 `AwardEarned` call that requests ID 50 | `0x15309D` |
| TU6 `PostPlaylistDownloadProcess` call to `ApplyStatFixups` | `0x1ABDF0` |
| TU6 `ApplyStatFixups` named-stat write | `0x35414` |
| TU6 offline `PostPlaylistDownloadProcess` call | `0x1AC069` |
| TU6 `StatFixups` config array and its `MinimumValue` and `StatName` members | `0x23166`, `0x23199`, `0x231CA` |
| TU6 `ApplyStatFixups` save call | `0x35584` |

## Disc files and checksums

Both uploads match the published disc table of contents by size and MD5. The English configuration's SHA-1 also matches the value embedded in `default.xex`. I previously listed the executable's embedded `geargame.xxx` digest as the whole-file SHA-1. The correct whole-file SHA-1 for the raw disc package is below. [Published Xbox360TOC](https://www.scribd.com/document/656546159/Xbox360TOC)

| File | Bytes | MD5 | Whole-file SHA-1 |
| --- | ---: | --- | --- |
| `GearGame.xxx` | 31,981,568 | `1cafb1269265b6b311d3761181cdf2d7` | `7a94f433a5864d1b00cf02ae2414aede544971f4` |
| `Coalesced_INT.bin` | 2,671,818 | `e227ee0aeaed3d23d67e2655d052d2cd` | `8b665d1552caa19265645f0ff2c6695576155347` |

Run this in Mac Terminal. It reads `/input/game.iso` from the existing `gears3-extract` container, even if it is stopped. Docker needs about 9 GB of temporary space for the helper container. The extracted files go to `~/Downloads/gears3-socialite`. [Docker copy](https://docs.docker.com/reference/cli/docker/container/cp/) · [xdvdfs copy-out](https://github.com/antangelo/xdvdfs#xiso-commands)

```sh
(
  set -e
  set -o pipefail
  out="$HOME/Downloads/gears3-socialite"
  mkdir -p "$out"
  image="$(docker inspect --type container --format '{{.Image}}' gears3-extract)"
  cid="$(docker create --network none --cap-drop ALL --entrypoint /bin/sh "$image" -ec '
    mkdir -p /tmp/socialite
    for file in GearGame.xxx Coalesced_INT.bin; do
      xdvdfs copy-out /tmp/game.iso "/GearGame/CookedXbox360/$file" "/tmp/socialite/$file"
    done
  ')"
  trap 'docker rm -f "$cid" >/dev/null' EXIT

  docker cp gears3-extract:/input/game.iso - | docker cp - "$cid:/tmp/"
  docker start -a "$cid"
  docker cp "$cid:/tmp/socialite/." "$out/"
  shasum -a 1 "$out/GearGame.xxx" "$out/Coalesced_INT.bin"
)
```
