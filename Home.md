Welcome to the Encounter wiki!

Note: Wiki syntax is on https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/about-task-lists

## Current status
- Game work
  - Known issues
    - :white_check_mark: The text input does not properly reset when an error is detected (cursor does not go back to start and the old text is not erased)
    - [ ] The clock wraps around back to 9:59:59 instead of triggering a game over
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
    - [ ] Language selection (if multiple languages on the same disk)
    - [ ] Menu choice to enable/disable sound/music
    - [ ] Disk check system (validating the floppy is not corrupted)
      - [ ] Stretch goal -> Implement a disk copy system to allow the disk to be duplicated easily
  - Audio
    - Music: 
      - Music player
        - :white_check_mark: Integrate the Arkos Player into the game
        - [ ] Validate that we can play sub-tunes from the same file (for the main game)
    - Music sequences
      - [ ] Jingle music 50%
      - [ ] Game music 0%
      - [ ] Credits music 0%
      - :white_check_mark: Intro music 100%
    - Sound effects
      - [ ] Dog barking
- Localization
  - Languages
    - :white_check_mark: English
    - [ ] French
    - [ ] Others? (Spanish, German, ...)
  - Format
    - [ ] Check if all languages can fit on a single floppy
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