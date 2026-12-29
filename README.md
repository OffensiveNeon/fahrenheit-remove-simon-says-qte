# Fahrenheit: Indigo Prophecy Remastered — Remove Simon Says QTE (Auto-Pass)

![Before and after](images/header.jpg)

**Version 0.2 (beta)** · by NeonGamingMods

Works with the **Remastered version on Steam** and the **original 2005 game on GOG** (new in 0.2).

## Description

Quick Time Events pass on their own, and you never see them.

- Simon Says QTEs (the colored direction prompts) pass automatically. This covers both
  kinds: the ones that affect mental health (e.g. Reconstruction) and the ones where
  failing costs health and can end in a game over (e.g. The Storm).
- QTE graphics, sounds and captions ("GET READY!", "GREAT!", "LUCKY!", "FAILED!") are hidden.
- Normal action prompts and dialog choices still work as usual.

## Video

[![Showcase video: The Storm, original vs with mod](images/video_thumbnail.jpg)](https://www.youtube.com/watch?v=IjsLjBWAYjw)

## Download

Get the zip from the [latest release](../../releases/latest).

## Installation

1. Close the game and extract the zip files to the game folder.
2. Double-click `Install.bat`.
3. That is all. Play.

The original exe is also backed up the first time you install.

Double-click `Uninstall.bat` to uninstall the mod.

### If something goes wrong

The mod only changes the game exe (`FahrenheitSub.exe` in the Remaster, `Fahrenheit.exe` in the
2005 game) and some caption text in `BigFile_PC.d02`. It doesn't touch your saves. If the game won't start or acts strange, run `Uninstall.bat`.
If that doesn't help, Steam can always restore the original files: right-click the game →
**Properties → Installed Files → Verify integrity of game files**. On GOG, reinstall the game.

## Known limits (beta)

- Tested in Reconstruction, Lost Love, The Storm and The Fugitive, on both versions. Let me know if another chapter has problems.
- Meter mini-games (alternating two keys) still have to be played.
- Mood bars and lives counter still show.
- In non-English languages, the "GET READY!" / "GREAT!" / "FAILED!" text may still appear
  (auto-pass still works).

## Requirements

The Remastered version on Steam, or the original 2005 game from GOG. Nothing else to install.

The GOG version of the Remaster is untested. If your files don't match a version the mod
knows, the installer leaves them untouched.

## Antivirus warnings

Some antivirus tools and browsers flag batch files that start PowerShell. That's a false
positive. `patch.ps1` is a plain-text script you can read before running: it changes a few
bytes in the game exe (every change is listed at the top of the script) and refuses
to write anything if your files don't match the expected version.

If Windows shows a blue "Windows protected your PC" box when you run `Install.bat`, click
**More info → Run anyway**. Or, before extracting, right-click the zip → **Properties** →
tick **Unblock** → OK.

## Screenshots

| | |
|---|---|
| ![](images/compare_01.jpg) | ![](images/compare_02.jpg) |
| ![](images/compare_03.jpg) | ![](images/compare_04.jpg) |
| ![](images/compare_05.jpg) | ![](images/compare_06.jpg) |
| ![](images/compare_07.jpg) | ![](images/compare_08.jpg) |

## Support

Found a problem? Open an [issue](../../issues).

## Shout outs

To mah boy Claude Opus 5.5 (Anthropic) for helping with reverse engineering and patch scripts.

## License

The patch scripts (`patch.ps1`, `Install.bat`, `Uninstall.bat`) are released under the
[MIT License](LICENSE).

Not affiliated with Quantic Dream, Aspyr or the game's publishers. No game files are
included in this repository. Fahrenheit: Indigo Prophecy Remastered and its assets are
the property of their respective owners.
