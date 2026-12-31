# ArmPlay mods

Copies of the Mario Kart Wii mod packs that the ArmPlay app downloads, hosted here with the permission of their creator. The files are the creator's own releases, unchanged. ArmPlay adds only what it needs to run them (its own Riivolution save-folder line, and a My Stuff folder so Honorable Mentions can use the Midnight 2 Music Pack) in its own copy on the phone; nothing here is modified.

## Mario Kart Midnight, by Mayro

All in-game credits in the packs are kept as they are.

- Mario Kart Midnight (v1.5 beta): https://mkwiiki.org/wiki/Mario_Kart_Midnight
- Mario Kart Midnight 2 (v1.2): https://mkwiiki.org/wiki/Mario_Kart_Midnight_2
- Mario Kart Midnight: Honorable Mentions: https://mkwiiki.org/wiki/Mario_Kart_Midnight:_Honorable_Mentions (not hosted here yet)
- Mario Kart Midnight 2: Honorable Mentions (v10): https://mkwiiki.org/wiki/Mario_Kart_Midnight_2:_Honorable_Mentions
- Midnight 2 Music Pack: https://mkwiiki.org/wiki/Midnight_2_Music_Pack

### Music credits

The music in these packs is by many artists. Their credits are on each pack's wiki page above (the track lists name the music and who made it). Please look there before reusing any of it.

## ArmPlay Tanks (Wii Play, USA disc RHAE01)

ArmPlay's own mod for Tanks! in Wii Play: 4 players (P3 green, P4 yellow, with their own Miis, scores and Results), all 100 missions in 2-player mode, a friendly-fire switch and player loadouts (shells at once, bounces, shell speed, movement, mines). It's a Riivolution mod.

`tanks/ArmPlayTanks.xml` in this repository (ArmPlay downloads it from here, so a new version is just a new commit; the `tanks` release holds an older copy) has, ArmPlay's code patches and options only. It holds no game files and no game code: the checks of the game's original instructions are left out. The mod also needs P3/P4 versions of two of the game's own files (`Common/RPTnkScene/common.carc` and `US/RPTnkScene/local.carc`: new tank colours, cursors, balloons and score panels). Those are made from your own disc and never hosted here: ArmPlay builds them on your phone from your Wii Play disc when you turn the mod on.

## Files

The files are in this repository's Releases. The two large packs are split in two because GitHub release files must be under 2 GiB; join the parts in order to get the original zip:

- `mario-kart-midnight-1.5.zip.part1` + `.part2`: Mario Kart Midnight v1.5-beta.zip (MD5 dd690a53a518d365cb457998b3fca419)
- `mario-kart-midnight-2-1.2.zip.part1` + `.part2`: Mario Kart Midnight 2 v1.2 [Normal].zip (MD5 429360197703af90c1f497bdc9f14a9a)
- `mario-kart-midnight-2-hm-v10.zip`: mario_kart_midnight_2_hm_v10.zip (MD5 9d8b8f4bd25c67b620c50de6a4c6658f)
- `mario-kart-midnight-2-music-pack.zip`: Mario Kart Midnight 2 Music Pack.zip (MD5 cd029880a285005bf4a8e432099d9217)

Windows: `copy /b part1 + part2 out.zip`. macOS/Linux: `cat part1 part2 > out.zip`.

If you made one of these and want it taken down, open an issue or contact the ArmPlay owner and it will be removed.
