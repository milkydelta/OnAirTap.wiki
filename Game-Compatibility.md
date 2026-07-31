This page documents all of the games tested with OnAirTap.

If you have played a game that is not on this list, please leave a comment [here](https://github.com/milkydelta/OnAirTap/issues/14).
If you play a game that is on this list, but an update has made it incompatible, also leave a comment.

# Confirmed working

## Beat Saber
Known Quirks:
 - Requires All3 Compositing
### v1.40.8
 - Loader tested: BSIPA
 - First tested: 2026-05-06 by LumKitty
### v1.42.3
 - Loader tested: BepInEx5
 - First tested: 2026-04-15 by milkydelta
### v1.43.0 
 - Loaders tested: BepInEx5, BSIPA
 - First tested (BepInEx5): 2026-05-04 by milkydelta
 - First tested (BSIPA): Unknown. Possible values:
   - 2026-05-05 by milkydelta
   - 2026-05-06 by LumKitty
   - 2026-05-06 by milkydelta
### v1.44
 - Loader tested: BSIPA
 - First tested: 2026-06-14 by mercurial_world
### v1.44.2
 - Loader tested: BSIPA
 - First tested: 2026-07-16 by milkydelta
 - Known Quirks:
   - Proper compositing requires a slight alteration in OBS.

## Open Brush
Known Quirks:
 - BepInEx.cfg requires `HideManagerGameObject = true`
### v2.25.0
 - Loader tested: BepInEx5
 - First tested: 2026-04-15 by milkydelta
 - Notes:
    - This was the latest GitHub version when I made the first demo video.
      I was using the Steam release, and I wasn't checking the versions, so this was probably the one I was running.
### v2.29.0
 - Loader tested: BepInEx5, Melon (0.7.3)
 - First tested (BepInEx5): 2026-06-15 by milkydelta
 - First tested (Melon): 2026-07-17 by milkydelta
 

# Confirmed not working
### Rumble
 - Examined 2026-07-09 by milkydelta
 - Reasons:
    - Uses Camera Kit, not Unity SDK
    - [Unity SDK was removed on 2026-02-25](https://steamdb.info/depot/890551/history/?changeid=M:2872407621191030182)

### Hotdogs, Horseshoes, and Hand Grenades
 - Loaders tested: BepInEx5, Melon
 - Tested and Examined 2026-07-09 by milkydelta
 - Reasons:
    - Unity 5.6
    - SDK < 1.5 (LIV_MR.dll)