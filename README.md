[README.txt](https://github.com/user-attachments/files/35881492/README.txt)
# RANDOMIZE EVE
Item Shuffle Randomizer For Parasite Eve (PS1) Via Emulator 
=================================================================
 RANDOMIZE EVE - EXCEL'S ITEM SHUFFLE RANDOMIZER
 v1.1 LAUNCH EDITION
- An item randomizer for Parasite Eve (PlayStation, USA)
 Vibecoded By E.Limes
=================================================================

CONTENTS
  1. What it does
  2. What you need
  3. How to run it
  4. The options
  5. Seeds, settings codes and spoilers
  6. What is not randomized
  7. Behind the scenes: how it was made to work
  8. Troubleshooting
  9. Files


1. WHAT IT DOES
-----------------------------------------------------------------
Randomize Eve shuffles the items in Parasite Eve's chests and makes
new randomized copies of both discs for you to play in an emulator.
You choose how wild it gets: a fair shuffle that keeps weapons and
armor close to their normal strength, or "Open the Floodgates" with
powerful gear from the Chrysler Building scattered everywhere. You
can also choose which outfit Aya wears for the whole game.

Your own discs are only read, never changed. No game discs or game
files come with this app. See the preview folder for screenshots.


2. WHAT YOU NEED
-----------------------------------------------------------------
  - Windows 10 or 11.
  - Microsoft Edge (built into Windows) or Google Chrome. The app's
    window opens in one of them.
  - Your own Parasite Eve (USA) Disc 1 and Disc 2 as .bin + .cue
    files: raw MODE2/2352 dumps such as Redump-style rips
    (SLUS-00662 and SLUS-00668). Other regions, or discs that were
    already patched, are refused.
  - About 1.2 GB of free space for each randomized game.
  - A PlayStation emulator, such as DuckStation.
  Nothing needs installing: a small Java runtime is included and is
  only used by this app.


3. HOW TO RUN IT
-----------------------------------------------------------------
  1. Right-click the zip > Extract All. It won't work from inside the
     zip preview.
  2. Double-click "Launch Randomize Eve.bat" in the extracted folder.
     The first time, Windows may show "Windows protected your PC".
     That appears for any downloaded app from a small creator: click
     "More info" then "Run anyway".
  3. In the window, choose your Disc 1 and Disc 2 .bin files. Each one
     is checked and shows a tick when it's a supported original.
  4. Pick your options and a seed (or press "New seed"), then press
     RANDOMIZE. A progress bar shows the build. It takes about a
     minute.
  5. Press "Open the output folder" and load the .m3u file (or Disc
     1's .cue) in your emulator. Start a NEW GAME.
  Your discs, folder, options and volume are remembered next time.
  The randomizer closes by itself about 25 seconds after you close
  its window, unless a build is still running.


4. THE OPTIONS
-----------------------------------------------------------------
The game has 134 item chests the randomizer can change.

PRESETS
  Standard ............. fair shuffle, gear kept close to its normal
                         strength and story day
  Open the Floodgates .. Chrysler Building loot everywhere, no limits
  Custom ............... shown when you change any option yourself
  Picking a preset keeps your outfit choice.

SHUFFLE ORDINARY ITEMS (on/off)
  Medicine, ammo, boosters, Tools and other items swap between
  chests anywhere in the game.

INCLUDE RANDOM CHESTS (on/off)
  45 chests normally pick between two or more items when they're
  opened. When this is on, each picks one item for your seed (with
  its normal odds) and always gives it, so the spoiler list is
  exact. When it's off, they stay random as in the normal game.

SHUFFLE WEAPONS AND ARMOR (on/off)
  29 gear chests (18 weapons, 11 armor). Weapons only swap with
  weapons and armor with armor.

GEAR STRENGTH LIMIT (1.75x / 2.5x / off)
  How much stronger or weaker a chest's gear can become. Strength is
  Attack for weapons and Defense + PE Defense for armor, read from
  the game's own item data. 1.75x is the recommended fair setting.

GEAR DAY LIMIT (on/off)
  Gear moves at most one story day from where it normally is, so you
  won't find Day 5 guns on Day 1.

CHRYSLER BUILDING ITEMS (off / some / lots)
  Adds loot that normally only appears in the Chrysler Building (the
  EX game after the ending): 88 items in all, made up of 29 ordinary
  items (Full Cure, +3 and +4 boosters and more), 35 weapons and 24
  armor.
    Some = about 1 chest in 4 of each kind, Lots = about 1 in 2.
  Each Chrysler item appears at most once per seed. Chrysler gear
  still follows the strength and day limits if they're on: it counts
  as "Day 6", so with the day limit on it only appears in Day 5
  chests. The items they replace are left out of that game and listed
  at the end of the spoiler file, so "Lots" may leave you with less
  ammo, medicine or Tools than usual. T Cards are never added, because
  they do nothing in the main game.

AYA'S OUTFIT (default / black dress / jacket / grey coat)
  Default ...... the black dress on Day 1, then the jacket, as normal
  Black dress .. the dress for the whole game, including Disc 2
  Jacket ....... the jacket for the whole game, including Day 1
  Grey coat .... the dress with the long grey coat from the opening
                 scene, for the whole game
  Cutscenes, door scenes and combat all play normally in every
  outfit, and Aya keeps her original hitboxes. The outfit doesn't
  change where any items go. What stays the same: the opening
  scenes with the grey coat, the pre-rendered movies (they're
  videos), and the dressing-room mirrors, which still show the dress.

MUSIC AND SOUND
  The music button and slider (top right) control "Out of Phase",
  which loops seamlessly. The SFX button and slider control the
  click and chime sounds. If the music doesn't start, click anywhere
  in the window.


5. SEEDS, SETTINGS CODES AND SPOILERS
-----------------------------------------------------------------
  - A seed is 1-32 letters, numbers, - or _ (capital letters matter).
  - The same seed and settings always make exactly the same discs, so
    you can race a friend: share your seed and settings code.
  - The settings code appears in the window, for example o1r1g1s2d1c0a3:
      o = ordinary items     1 on, 0 off
      r = random chests      1 included, 0 left random
      g = weapons and armor  1 on, 0 off
      s = strength limit     2 = 1.75x, 1 = 2.5x, 0 = off
      d = day limit          1 on, 0 off
      c = Chrysler items     0 off, 1 some, 2 lots
      a = outfit (optional)  a1 dress, a2 jacket, a3 grey coat
    The outfit never changes the item layout, so a seed gives the same
    items with any outfit.
  - Each build makes a folder named after the seed and settings, with
    both discs (.bin/.cue), an .m3u playlist and
    "SPOILERS - ....txt", which lists every chest's new item (and for
    gear, its story day and strength change). Don't open it if you
    want to be surprised.


6. WHAT IS NOT RANDOMIZED
-----------------------------------------------------------------
  Key items, story items, gifts from characters, shops, Wayne's junk
  trades and enemy drops stay where they are, so the story plays out
  as normal and every seed can be finished. Only chests change.


7. BEHIND THE SCENES: HOW IT WAS MADE TO WORK
-----------------------------------------------------------------
Every feature was tested in real playthroughs, including full runs
from start to finish. Here's what it took:

FINDING THE CHESTS
  The game has no simple item list for chests. Each room runs its own
  little script, so the randomizer finds every "give item" command
  and traces where its item number comes from. Random chests roll a
  number from 0-99 first, so every possible roll was checked to make
  sure the new item always comes out. Each edited part of the disc
  also gets its error-checking data rebuilt, the same way a real
  pressed disc has it, so emulators read it like the original.

FAIR GEAR
  Weapon and armor strength comes from the game's own item table,
  and the shuffle only accepts layouts that keep every chest within
  the strength and day limits. Thousands of seeds were tested to make
  sure every allowed layout is equally likely and no limit is ever
  broken.

CHRYSLER ITEMS
  A test disc put six Chrysler-only items into Day 1 chests to prove
  they work in the main game. Names, weapons, armor stats, item use,
  and saving and loading all worked. The T Cards were the one dud
  (nothing happens with Torres, and Wayne only uses them late), so
  they were removed to give the good stuff more room.

AYA'S OUTFITS
  Each room tells the game which outfit to load, so the first try just
  changed that setting in every room. It broke badly: twisted limbs,
  long stretched polygons and even a crash in cutscenes and door
  scenes. The reason is that the outfits have different skeletons:
    - the dress has 31 bones (including 2 for the slit skirt flap)
    - the jacket has 29
    - the grey coat has 23 (no finger bones, and a different order)
  Every animation has one track per bone, so a room's cutscenes only
  fit the skeleton they were made for. Under a jacket animation, the
  dress's two flap bones were never moved (the stretched strips), and
  a 30-track animation on the 29-bone jacket wrote past the end of
  Aya's memory (the crash).
  The fix was to rebuild the models themselves, so each outfit fits
  the other's skeleton exactly:
    - Dress for the whole game: the skirt flap is merged into the shin
      bone, giving the jacket's exact 29-bone layout.
    - Jacket for the whole game: two empty "flap" bones are added,
      giving the dress's 31-bone layout.
    - Grey coat: every coat bone is matched to the dress and jacket
      skeletons, and the missing finger bones are added as empty
      markers.
  No room is changed, so every cutscene still plays on the skeleton
  it was made for. Only the look changes. The models are rebuilt from
  your own disc while it builds, so no game data is shipped.

THE GREY COAT'S HITBOXES
  The coat looked perfect, but on Day 1 Aya couldn't take the key
  from the body. Two things were different:
    - The coat had 11 collision spheres instead of the usual 15 (none
      on the upper arms or thighs), which shifted the game's list.
    - Its body radius was 95 instead of 65, so the game kept Aya too
      far from the body to reach it.
  Now every rebuilt outfit takes all its physical data (collision
  spheres, body size) from the outfit it replaces, and only its look
  from the new one. Aya's hitboxes are identical to the original game
  in every outfit.

THE MUSIC LOOP
  "Out of Phase" plays its 103-second loop twice and then fades out
  for 20 seconds, which left a long break when the whole file was
  looped. The two passes were compared sample by sample to find the
  point where they are 99.96% identical, and the app now jumps back
  there on a shared zero crossing, before the fade starts. It plays
  through the browser's audio engine, so the loop is seamless.


8. TROUBLESHOOTING
-----------------------------------------------------------------
  - "Some files are missing": extract the whole zip first.
  - "Windows protected your PC": click More info > Run anyway.
  - Nothing opens: make sure Microsoft Edge or Google Chrome is
    installed.
  - A disc shows a cross: use the original USA .bin (Disc 1 for the
    Disc 1 box). Already-randomized discs are refused on purpose.
  - "Output for this seed and settings already exists": press New
    seed, or delete or rename the old folder.
  - "The randomizer has stopped": close the window and run Launch
    Randomize Eve again.
  - Settings are saved in %APPDATA%\RandomizeEve\settings.json.


9. FILES
-----------------------------------------------------------------
  Launch Randomize Eve.bat  the launcher
  RandomizeEve.jar          the randomizer
  runtime\                  a small Java runtime used only by this app
  app\                      the window (page, background art, music)
  data\                     the chest list and the Chrysler item list
  preview\                  screenshots of the app (not needed to run it)
  README.txt                this file

Parasite Eve is the property of its respective owners. Randomize Eve
is a free fan-made tool that changes your own legally owned copy.
Vibecoded By E.Limes.


<img width="1280" height="900" alt="01-main-window" src="https://github.com/user-attachments/assets/3d6f5871-b898-4b84-bf7e-449f5bc373f6" />
<img width="756" height="528" alt="02-item-options" src="https://github.com/user-attachments/assets/9b9f27b0-8854-4aba-a54d-95b8a0135c88" />
<img width="756" height="172" alt="03-aya-outfits" src="https://github.com/user-attachments/assets/bbfca5a0-7680-4785-a40c-861e70440025" />
<img width="756" height="334" alt="04-seed-and-build" src="https://github.com/user-attachments/assets/dd268654-b88f-4ee9-ac21-18b14e1ed0a2" />
<img width="1280" height="1500" alt="05-full-window" src="https://github.com/user-attachments/assets/e061f857-c724-439f-ab4d-a782a4c87d3a" />
