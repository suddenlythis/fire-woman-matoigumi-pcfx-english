# Fire Woman Matoigumi (PC-FX) English translation v1.0.1

An unofficial fan translation patch for **Fire Woman Matoigumi** (ファイアーウーマン纏組).
It contains only the changes to the game's data track, not the game: you need your own
disc image of **Fire Woman Matoigumi (Japan)**.

**[Download the patch (v1.0.1)](https://github.com/suddenlythis/fire-woman-matoigumi-pcfx-english/releases/tag/v1.0.1)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

> **New in v1.0.1:** fixes a crash to the PC-FX BIOS screen after leaving the GPS. If you
> have v1.0, patch your original Japanese Track 2 again with the v1.0.1 patch (it does not
> apply to a v1.0-patched file). In-game saves made with v1.0 carry over: load them with
> Load Game from the title screen. Do not use a save state made with v1.0: it keeps the old
> program in memory, crash included.

<p align="center">
  <img src="screenshots/01-title.png" width="240" alt="Title screen with the new English logo">
</p>

## Progress

| Area | Status | Details |
|---|---|---|
| English font and text system | Done | A new narrow Latin font: 37 letters a line where the Japanese had 19 characters, four lines a box |
| Dialogue and narration | Done | The whole script: 9,195 lines of story, club, date, event and ending text |
| Menus and system text | Done | Infirmary menu, status pages, moves, GPS, PC menu, save and load, settings and choices: 407 program strings |
| Name entry | Done | An English letter grid replaces the kana grid. Names and nicknames of up to 10 letters |
| Voiced scenes with no text | Done | Every voiced scene the original plays with no text on screen was translated and subtitled: the narrator's opening, the narrations between scenes, the eavesdropping scenes, the holiday recaps and more |
| Ending movies | Done | All 13 ending movies are subtitled in English |
| Opening movie | Done | The English opening of the later PlayStation version, converted to the PC-FX's video format, ending on the new English logo |
| Title and logos | Done | A new English logo, drawn for this translation, on the title screen, in the opening and on the save screens |
| Graphics with Japanese text | Done | Every graphic with Japanese text was redrawn in English: campus map, profiles, status pages, move plates, the fight display, menus and choice buttons, schedule boards, save and settings screens (the two exceptions are under [Not translated](#not-translated)) |
| Tested on | Mednafen 1.32.1 | Not tested on other emulators or on real hardware |

**Note:** The opening has been changed to the PlayStation version
(because it's far superior for this one thing, and the names translated to English in the FMV),
it was converted to the PC-FX's video format, and it ends with a new English logo based on the Japanese design.
Everything else is the same for the PC-FX version as it was when it released.

Details are in [What is in English](#what-is-in-english),
[What was changed in the game](#what-was-changed-in-the-game),
[Not translated](#not-translated) and [Known issues](#known-issues) below.

## About the game

Fire Woman Matoigumi is a dating sim with fighting, for the NEC PC-FX. Its own
box calls it "the definitive RPG-style romance-fighting simulation (lol)".

| | |
|---|---|
| Released | 20 December 1996, Japan only |
| Publisher | NEC Home Electronics, with Tokuma Shoten |
| Developer | HuneX |
| Product code | FXNHE634 |
| Disc | [Redump entry](http://redump.org/disc/37884/) |

It was never released outside Japan, and this is the first time it has been released in English.

**The story.** Golden Week is over. You transfer to Shirasagi Academy, a Tokyo school
so proud of its freedom that trouble breaks out every day. Three girls keep the peace
there: the Matoigumi, named after the fire brigades of old Edo. On your first day you
step into a fight, and the Matoigumi take you in as their newest member.

**How it plays.** One school year, from May to March. Each day you choose what to do
from the Matoigumi's base in the infirmary: practise at a club, look around the campus,
talk to the others, or rest. Clubs raise your abilities, and the fighting clubs teach
you moves for the brawls you get into while keeping the peace. A move is set to each of
the PC-FX pad's six buttons. Along the way you get to know the girls of the school, and
one of thirteen endings is waiting in March.

## Why the PC-FX version

The game was ported to the PlayStation in 1998. This translation is of the PC-FX
original, which:

- loads faster: screen changes and saving and loading take longer in the port
  (Japanese Wikipedia, and players' comments), and every fight in the port starts
  with a loading wait,
- has the better picture and sound: the port is described as having blurrier images
  and a lower audio bitrate (Japanese Wikipedia),
- plays its animated scenes as full-motion video, and has a Screening Room for
  watching them again,
- has content the port does not: a secret "Nakamura Sadao Support Group" event,
  Miyuki's first appearance through Ms. Aoyama, the Principal's end-of-term speech, a
  different first meeting with Koji, extra quiz and gag content at the Kenpo Society,
  the NEC and Tokuma Shoten tie-ins at the school festival and its own staff roll,
- has the fight balance one Japanese reviewer finds "more exhilarating and fun" for a
  single player.

The PC-FX script differs from the PlayStation script in places.

That being said, the PlayStation version's opening movie is excellent, and that is why
it was used here instead.

## Screenshots

| | |
|---|---|
| ![The opening: Katsuragi Sayaka, the Second Matoi](screenshots/02-opening.png) | ![The new English logo at the end of the opening](screenshots/03-opening-logo.png) |
| ![The narrator over the campus map](screenshots/04-narration.png) | ![The English name entry](screenshots/05-name-entry.png) |
| ![Entering a birthday](screenshots/06-birthday.png) | ![Ms. Aoyama checks your details](screenshots/07-profile.png) |
| ![The first fight](screenshots/08-first-fight.png) | ![Ryoko, the First Matoi](screenshots/09-ryoko.png) |
| ![A choice in the infirmary](screenshots/10-choice.png) | ![A voiced narration, now subtitled](screenshots/11-voice-subtitles.png) |
| ![The infirmary menu](screenshots/12-hq-menu.png) | ![The student ID page of the status screen](screenshots/13-student-id.png) |
| ![The Moves page](screenshots/14-moves.png) | ![Dr. Muho explains the GPS](screenshots/15-gps.png) |
| ![Practice results at the Boxing Club](screenshots/16-boxing-practice.png) | ![The save screen](screenshots/17-save.png) |
| ![The screen after quitting](screenshots/18-nice-work.png) | ![The Screening Room](screenshots/19-screening-room.png) |
| ![An ending movie with subtitles](screenshots/20-ending.png) |  |

## Installing

Short version: patch **Track 2** of your disc image with the `.xdelta` file, keep the
file name, and open your usual `.cue`.

Full instructions, with the checksums to verify your image and the result, are in
[INSTALL.md](INSTALL.md).

Start a new game after patching, rather than loading a save state made on the Japanese
game.

## About this translation

Names follow the game's own spellings where it has them, the PC-FX manual and the
official strategy guide printed in AnimeFreak FX Vol. 5.

Voices: every voiced line in the story is subtitled, both in the game itself (such as the narrator,
who had no Japanese text on screen) and in the movies (which had no Japanese text
either).

AI was used to assist with the code and translation.

## What is in English

- The whole script: the story, the clubs, the dates and events, the fights and the
  endings.
- Menus: the infirmary menu (Practice, Status, GPS, Talk, PC, Rest, Leave), the status
  pages, moves, the GPS, the PC menu (Save, Load, Settings, Quit Game), settings, and
  every choice in conversations.
- Name entry: an English letter grid, and an English birthday, year and blood type
  picker.
- Subtitles for every voiced scene that has no text in the original:
  - the narrator's opening and the narrations between scenes,
  - the eavesdropping and peeping scenes, Dr. Muho's tape, the Christmas Eve snowball
    fight, and the Principal's closing-ceremony and graduation speeches,
  - the six holiday recaps with Dr. Muho at the summer and winter breaks,
  - all 13 ending movies, about 7 minutes in all.
- The opening movie: the English opening of the PlayStation version, converted to the
  PC-FX's video format, with the new English logo at its end.
- A new English logo, drawn for this translation, on the title screen, at the end of
  the opening and on the save and load screens.
- Every graphic with Japanese text, redrawn in English: the campus map, the girls'
  profile cards, the status pages, the move plates and the fight display, menu and
  choice buttons, the weekly schedule boards, the save, load and settings screens, and
  the screen shown after quitting. The two exceptions are listed under Not translated.

The short animated clips that play at the summer and winter breaks (and in the
Screening Room) have no speech or sound of their own, so there is nothing in them to
subtitle. The narration heard with them is Dr. Muho's holiday recap, which is
subtitled.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the
game stores and draws its text. Nothing about the rules, the story or the content was
changed.

Text
- A new Latin font, 6 pixels a letter, drawn by the game's own text routine. A line
  holds 37 letters where the Japanese held 19 characters.
- English is stored compressed with a dictionary of common words and phrases, and
  text that does not fit where the Japanese was is moved to free space.
- Name entry uses an English letter grid. The Japanese game also asks for the
  reading of each name in kana; the English game skips those steps.
- In choices, the heart cursor follows where the options actually fall in the English
  text.

Movies
- The opening is the English opening of the PlayStation version, converted to the
  PC-FX's motion-JPEG format with its stereo sound, in place of the PC-FX opening,
  whose Japanese captions are drawn into the moving pictures. The English logo at its
  end was drawn for this translation.
- The 13 ending movies have English subtitles drawn into the picture. They are stored
  at the end of the data track, which is why the patched track is larger than the
  original.

Subtitles for voiced scenes
- Scenes run by the game's script show their subtitles in the normal text box, in time
  with the voice. The holiday recaps, which run outside the script, have the same
  subtitles added to their program.

- The narrator and the other voiced scenes had no Japanese text on screen. Their lines
were translated and added as subtitles.
- At the start of a new game the narrator used to begin over a black screen. The
picture now fades in first, so the narration starts together with it.
- On the campus map, the two vertical red name tags were replaced with one horizontal
banner.

## Not translated

- The small banner shown when you learn a move still reads 習得 ("learned").
- Writing that is part of the background art, such as signboards, the 努力 ("effort")
  banner in the gym and 白鷺 ("Shirasagi") on the boxing ring, is left as it is.
- The song in the opening is not subtitled.
- A trailer for another game on the disc, Hatsukoi Monogatari, is left as it is.
- The short spoken send-off lines heard when you start a game or reset are not
  subtitled: they play over a black screen.

## Known issues

- The font is fixed-width: every letter has the same slot.
- Names are limited to 10 letters.

## Technical

- One file of the disc image is changed: Track 2, the data track. Track 1 (audio) is
  untouched.
- The patched Track 2 is 705,783,456 bytes, larger than the original's 594,573,840,
  because the subtitled ending movies are added at its end. The whole patched image is
  about 68 minutes long. Sector error-correction data is computed for every changed and
  added sector.
- The patch is made against the Redump image and will not apply to any other file.
- A save state made on the Japanese game keeps the old program and text in memory, so
  boot the game fresh after patching. A save made with the Japanese game stores names
  in Japanese letters, so start a new game.
- In-game saves made with v1.0 carry over to v1.0.1: load them with Load Game. Save
  states made with v1.0 keep the old program, so do not load those.
- Tested on Mednafen 1.32.1 with the PC-FX BIOS. Not tested on other emulators or on
  real hardware.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0.1 | 2026-11-29 | Fixed a crash to the PC-FX BIOS screen after leaving the GPS. Patch the original Japanese Track 2, not a v1.0-patched one |
| v1.0 | 2026-11-29 | First release. Full script, menus, English name entry, subtitles for every voiced scene without text and for all 13 endings, the English opening, a new English logo, and every graphic with Japanese text redrawn in English |

---

This is an unofficial, non-commercial fan work. Fire Woman Matoigumi and everything in
it belong to their owners. The patch contains no game data that can be used without an
original disc image.
