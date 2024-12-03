Welcome to the Encounter wiki!

Note: Wiki syntax is on https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/about-task-lists

## Current status
- Splash/Jingle Section
  - :x: ~~Need a different pattern for the second half of the music when the Defence Force logo appears~~ Good enough as it is now
- Game Intro
  - :white_check_mark: Move the achievement list before the typewriter sequence
- Game Outro
  - :white_check_mark: Show the list of unlocked achievements and the percentage unlocked
  - :white_check_mark: Move the final score to the center line where the original score was displayed
- Loading screens
  - :white_check_mark: Show the tip of the day (save the number of launches to select the right tip so it's not always the same)
  - :x: ~~Possibly show a QR codes to the web page~~ Not enough memory or disk space
- Game work
  - Known issues
    - :white_check_mark: On the half way warning, the clock goes back to 1:59:59 instead of 0:59:59
    - :white_check_mark: The text input does not properly reset when an error is detected (cursor does not go back to start and the old text is not erased)
    - :white_check_mark: The scripting conditional jumps seem to have been broken at some point, so the dog and thug don't work properly
    - :white_check_mark: The inventory refresh should probably be done in a buffer to avoid the flickering
    - :white_check_mark: The text area is not cleared when removing the black tape from the window
    - :white_check_mark: Inspecting the safe after it's blown still show the closed door with the bomb
    - :white_check_mark:  Version 0.3 fails to load the game on OCI 0.1.13/0.1.16 
    - :white_check_mark:  Need to be able to skip the splash screen with a keyboard press
  - Scripting
    - :white_check_mark: Finish designing all the puzzles
    - :white_check_mark: Implement the puzzles in script
  - Settings/UI
    - :white_check_mark: Add a PAUSE option, since the game is realtime, with a few points removed from score each time paused is called. (more each time)
      - Note: Not everybody is fan of the negative points on pause, need to check if that's a problem or not.
    - :white_check_mark: Menu choice to enable/disable sound/music
    - :x: ~~Disk check system (validating the floppy is not corrupted)~~ No time or room for that
      :x: ~~Stretch goal -> Implement a disk copy system to allow the disk to be duplicated easily~~ No room on disk, but external tool is doable
    - :x: ~~Language selection (if multiple languages on the same disk)~~ No room on disk, will have one disk per language
  - Audio
    - Music: 
      - Music player
        - :white_check_mark: Integrate the Arkos Player into the game
        - :x: ~~Validate that we can play sub-tunes from the same file (for the main game)~~ Each tune is in a separate file
    - Music sequences
      - :white_check_mark: Jingle music 100%
      - :white_check_mark: Game music 100% (probably possible to add some here and there, but will depend of the remaining disk space)
      - :white_check_mark: Credits music 100% (technically reused the typewriter music, but that actually works ok)
      - :white_check_mark: Intro music 100%
    - Sound effects
      - :white_check_mark: a "beep" for the wrist watch beeping 
      - [ ] a lound screaming alarm (the mechanical type used in alarms, not electronic sounding alarm clocks style)
      - :white_check_mark: some "acid burning" for when making the hole in the door
      - :white_check_mark: 'shhhhh' sound effect for the fuse burning
      - :white_check_mark: some "pling" sound of a window breaking
      - [ ] some kind of "crunch" for when putting the rope around the window
      - [ ] some kind of "scrap" for when collecting the sulphur and saltepetre
      - [ ] some kind of "plonk plonk" for when using the mortar
      - :white_check_mark: some kind of "swoosh" for when throwing some item
      - :white_check_mark: some kind of "ziiip" for when equiping a protection suit (note: Could be better...)
      - [ ] sound of a river flowing
      - [ ] dog barking and growling
      - :white_check_mark: birds chirping
      - :white_check_mark: water dropping from a wet ceiling
      - [ ] foot steps
      - [ ] climbing up or down a ladder
      - :white_check_mark: sliding down a rope
      - :white_check_mark: door/cabinet opening
      - :white_check_mark: car trunk/door opening and closing
      - [ ] book/note/newspaper folding/page turning
      - [ ] some kind of "Hmmm hmmm" humming sound
- Localization
  - Languages
    - :white_check_mark: English
    - :white_check_mark: French
    - [ ] Others? (Spanish, German, ...)
  - Format
    - :x: ~~Check if all languages can fit on a single floppy~~ Not enough room disk, each language will be on a separate floppy
- Website
  - :white_check_mark: Have https://defence-force.org/index.php?page=games&game=encounter up and running
  - :white_check_mark: Create redirect from http://encounter.defence-force.org to https://defence-force.org/index.php?page=games&game=encounter 
- Release Process
  - Beta Testing
    - General feeling about how the game feels, if there are things which are not obvious or could be done differently
    - Actual game testing: Can the game be finished, are there non working options or combinations of actions, crashes, etc...
    - Compatibility testing: Does it run properly on physical machines using specific configurations:
      - Computer models:
        - Oric 1
        - Oric Atmos
        - Oric Telestrat
        - Oric Nova 64
        - Pravetz 8D
      - Disk systems:
        - Microdisc
        - Cumana
        - Jasmin
        - Cumana Reborn
        - Cumulus
        - Loci
    - Localization testing: 
        - How understandable are the texts: Wording, typos, grammatical mistakes...
        - Appearance issues: Alignement, truncation, and kerning
        - Untranslated content
  - Physical Release
    - [ ] Test on 3.5"
    - [ ] Test on 3"
    - [ ] Check if the stickers and inlays work or need to be redone

## Game engine workflow
When the game boots, here is what happens:
```mermaid
graph TD;
    Boot-->Jingle;
    Jingle-->Intro;
    Intro-->Game;
    Game-->Credits;
    Credits-->Intro;
```