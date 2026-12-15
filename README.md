# Rave Racer for Wii

Rave Racer (Namco, 1995, Arcade), ported to the Nintendo Wii by [WiiRevs](https://wiirevs.com).

This is a native port, not an emulator: the game's own program runs as native Wii code.

## Download

Get `raverace.zip` from [Releases](../../releases/latest).

## Bring your own ROMs

WiiRevs doesn't include or link to any game ROMs. You need the game's ROM files, as MAME's `raverace` set, dumped from a board you own. [ROMS.md](ROMS.md) lists them with their checksums.

## Install

1. You need a Wii with the [Homebrew Channel](https://wiibrew.org/wiki/Homebrew_Channel) and a FAT32 SD card. [Wii Hacks Guide](https://wii.hacks.guide) explains how.
2. Unzip `raverace.zip` to the root of the SD card. That gives you `apps/raverace/`.
3. Copy your ROM files into `sd:/wiirevs/raverace/`.
4. Start Rave Racer from the Homebrew Channel.

No room on the card? The game's folder can go on a USB drive instead, as `usb1:/wiirevs/raverace/` (the app stays on the SD card). When both have it, the SD card's is used.

If any ROM files are missing or wrong, the game says so when it starts.

On a PAL Wii set to 50 Hz, the game asks at each launch whether to switch to 60 Hz, which is recommended because the game runs at 60. To stop the question, set the Wii to 60 Hz (EuRGB60) in its settings.

## Controls

Hold the Wii Remote sideways and tilt it to steer (or use the D-pad's up and down): 1 or A accelerates, 2 brakes, the D-pad's right and left shift up and down, B changes the view, and - or + adds a coin. A Classic Controller steers with the stick: R accelerates and L brakes (both analog), A and B also accelerate and brake, X or ZR shifts up, Y or ZL shifts down, ZL and ZR together are the clutch, the D-pad's up changes the view, and - or + adds a coin. A GameCube controller steers with the stick: R accelerates and L brakes (both analog), A and B also accelerate and brake, Y shifts up, X shifts down, Z is the clutch, the D-pad's up changes the view, and Start or the D-pad's left adds a coin. Only the controller you last used plays. HOME (Z+Start on the GameCube controller) opens the menu: controls and buttons, tilt steering, rumble, widescreen, picture width (Full for flat screens, CRT to keep the sides on a CRT, 1:1 for an unscaled, slightly narrower picture), the rear-view mirror, sound, free play, the solo and time trial play times, each class's laps, and reset.

Free play is on: step on the gas to start. The game's records are saved, and the controller rumbles when you hit a wall, in skids, at the countdown and the start, and when time runs out.

## Don't redistribute or repackage

Only download WiiRevs releases from this repo's [Releases](../../releases/latest) page or via the [WiiRevs Pit Lane](https://github.com/wiirevs/pitlane) app. The files can't be redistributed or repackaged, so don't share copies, put them in other packs, collections or channel/forwarder injects, or modify the release. We can only help with official releases installed as described above, and a copy from elsewhere may be an old release whose bugs are fixed in the latest release.

## Feedback

Found a problem or have a question? Use [Issues](../../issues) or [Discussions](../../discussions).

## More

All the games: [wiirevs.com](https://wiirevs.com)

Rave Racer is a trademark of Bandai Namco Entertainment. Nintendo and Wii are trademarks of Nintendo. WiiRevs isn't affiliated with or endorsed by either.
