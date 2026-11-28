# Analysis V2.0 for Socialite

## Finding

A completed Local Versus match can award War Supporter credit on the original disc or matching Title Update 1 if the game has an active official event name and the relevant award check passes. The retail defaults leave that name unset. The controller and Options audit found no stock input that sets it.

The event name is held in `GearProfileSettings.EventWeaponSkinAwardName`. The persistent counter is `SpecialEventsPlayedMP`. War Supporter reaches its highest tier at 30 credits, at which point the game requests Socialite. See [the match-end findings](Gears3_Socialite_Analysis.md#what-the-code-does).

## What the player would do

Contemporary reports describe this sequence on early builds during an official event.

1. From the title screen, advance to the front end while signed in so it can load the event.
2. Open the party settings with **Back** and select **Local**.
3. Select **Versus → Execution** and set a one-round match. Fill with bots if available.
4. Complete the match and proceed through the results screen.
5. Check **Stats & Awards → Medals → War Supporter** for a new credit.

At 29/30, one qualifying credit is enough. A clean offline launch with no event loaded is expected to give zero credits. Map, date and control settings are not part of the event-credit condition. See [the historical reports and their limits](Gears3_Socialite_Analysis.md#what-that-means-for-2930).

## Later title updates

Title Update 2 adds an eligible playlist requirement and checks that the event award is registered. The early Local Versus sequence does not satisfy those additional requirements on its own. During the 2023 restoration, the official service provided a catch-up to 29/30 and a qualifying online event. [2023 restoration](https://www.trueachievements.com/n54192/gears-of-war-3-judgment-achievement-fix)

This is a static review of the retail files and historical reports. A physical console test was not performed.
