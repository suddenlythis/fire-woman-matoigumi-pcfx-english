# Installing the Fire Woman Matoigumi English translation (v1.0.1)

The download contains only the changes to the game's data track, not the game.
You need your own disc image of **Fire Woman Matoigumi (Japan)**.

## What you need

- A disc image of Fire Woman Matoigumi (Japan) as one `.cue` and two track `.bin` files,
  the form [Redump](http://redump.org/disc/37884/) catalogues (product code FXNHE634).
- One of those files gets patched, and it must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Fire Woman Matoigumi (Japan) (Track 2).bin` | 594,573,840 bytes | `153c8a5c3bfedf1432ca4d8911984acf86004917` |

  With any other file the patch will not apply. Track 1 (audio,
  `d843849a3879560e0f53a4c126b6a43c368ddc82`) is not changed.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. The download does
  not include a patching program.
- A PC-FX emulator. Mednafen needs the PC-FX BIOS (`pcfx.rom`) in its firmware folder.

## What is in the zip

| File | What it is |
|---|---|
| `FireWomanMatoigumi-EN-v1.0.1-Track2.xdelta` | The patch for Track 2, the game data |
| `Fire Woman Matoigumi EN.cue` | Optional cue sheet, only for the side-by-side alternative below. Most people do not need it |
| `README.txt` | The release notes |

## How to apply

Patch your Track 2 file with the `.xdelta`. Keep the file name, and open your usual
`.cue`. That is all.

### With Delta Patcher

1. **Original file** = your `Fire Woman Matoigumi (Japan) (Track 2).bin`
2. **XDelta patch** = `FireWomanMatoigumi-EN-v1.0.1-Track2.xdelta`
3. Tick **Backup original file** in the settings, then **Apply patch**.

### With the command line

xdelta3 writes a new file, so rename the original first:

```
ren "Fire Woman Matoigumi (Japan) (Track 2).bin" "Track 2 original.bin"
xdelta3 -d -s "Track 2 original.bin" FireWomanMatoigumi-EN-v1.0.1-Track2.xdelta "Fire Woman Matoigumi (Japan) (Track 2).bin"
```

### Check the result

| File | Size after patching | SHA-1 after patching |
|---|---|---|
| Track 2 | 705,783,456 bytes | `0f88e8b62a068243a64b0fb581f8559a3866d35f` |

The patched track is larger than the original because the subtitled ending movies are
added at its end. Your `.cue` still works as it is.

## Alternative: keep the Japanese and English discs side by side

Leave your Track 2 alone, save the patched file as
`Fire Woman Matoigumi EN (Track 2).bin` in the same folder, and open
`Fire Woman Matoigumi EN.cue` from the zip. That cue lists your original Track 1 plus
the patched Track 2. If your files are named differently, edit the names in it.

## After patching

Start a new game and boot fresh. A save state made on the Japanese game keeps the old
program and text in memory. A save made with the Japanese game stores names in
Japanese letters, which the English game cannot show properly.

## Updating from v1.0

Patch your **original Japanese** Track 2 again with the v1.0.1 patch: it does not apply
to a file already patched with v1.0. In-game saves made with v1.0 carry over; load them
with Load Game. Do not load a save state made with v1.0, which keeps the old program.

## Tested on

Mednafen 1.32.1. Not tested on other emulators or on real hardware.
