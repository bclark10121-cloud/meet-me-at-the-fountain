# Credits

Meet Me at the Fountain (One Good Roar until 0.12) is an original game. Its code, campus, rides, start screen and sound effects are made for it. What comes from elsewhere stands below. No personal names here (G1.11).

Unofficial fan project, not tied to any school.

## Map

- Streets, walks, buildings and places: (c) OpenStreetMap contributors, ODbL 1.0. https://www.openstreetmap.org/copyright
  Changes: cut to the campus and downtown, turned into meters, thinned out and baked into the game's own files. The baked map files are offered under the same licence, ODbL 1.0. https://opendatacommons.org/licenses/odbl/1-0/ Get them and the scripts that make them in the `map` folder of https://github.com/bclark10121-cloud/meet-me-at-the-fountain
- Heights: USGS 3DEP, U.S. Geological Survey. Public domain. https://www.usgs.gov/3d-elevation-program

## Music (found through the Patch.gg asset library)

- Start screen: "Semi-Funk" by Kevin MacLeod (incompetech.com, https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100083).
  Licensed Creative Commons Attribution 4.0 International. https://creativecommons.org/licenses/by/4.0/
  Changes: converted from MP3 to Ogg Vorbis, silence trimmed from both ends for looping, a short fade at the end, volume set, credit added to the Ogg comments.
- Riding: "Long Stroll" by Kevin MacLeod (incompetech.com, https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100174).
  Licensed Creative Commons Attribution 4.0 International. https://creativecommons.org/licenses/by/4.0/
  Changes: converted from MP3 to Ogg Vorbis, silence trimmed from both ends for looping, a short fade at the end, volume set, credit added to the Ogg comments.

The artist does not endorse this game.

- Graduation: the slow tune of "Pomp and Circumstance March No. 1" by Edward Elgar, 1901. Public domain. Played by this game's own bells in code (`tools/make_graduation.py`). No recording and no modern arrangement was used.

## Stars

- Star positions and brightness: d3-celestial by Olaf Frohn (https://github.com/ofrohn/d3-celestial), BSD 3-Clause, from the Extended Hipparcos Compilation (Anderson and Francis, 2012). The notice is in `data/BSD-d3-celestial.txt`. Line art is our own.

## Font

- Limelight by Sorkin Type Co. SIL Open Font License 1.1. The licence text is in `fonts/OFL-limelight.txt`.
- Noto Sans SC, JP and KR by Adobe, Noto Sans Arabic and Noto Sans Devanagari by The Noto Project Authors. SIL Open Font License 1.1. Changes: cut down to the letters of the game's languages at weight 600. The licence text is in `fonts/OFL-noto.txt`.

The painted shop signs downtown (`art/downtown/shop_signs.png`) use these too. Only the painted letters are in the game, not the fonts.

- SIL Open Font License 1.1 (https://openfontlicense.org): Righteous and Marcellus by Astigmatic, Coustard by The Coustard Project Authors (Vernon Adams), Graduate by Eduardo Tunni, Lilita One by Juan Montoreano, Lora by The Lora Project Authors (Cyreal), Sniglet by Haley Fiege with Brenda Gallo and Pablo Impallari, Fraunces by The Fraunces Project Authors, Space Mono by The Space Mono Project Authors, Cinzel Decorative by Natanael Gama, Rammetto One by The Rammetto Project Authors.
- Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0): Chewy by Font Diner, Inc DBA Sideshow.

## People

- 47 people drawn for this game with Google's Gemini image model and turned into 3D shapes with Meshy (https://www.meshy.ai), under the owner's own plan. Then given one skeleton, one body and our flat colors in Blender with our own scripts in `tools/people/`.

## Moves

- Universal Animation Library (Standard) by Quaternius. CC0 1.0 (https://creativecommons.org/publicdomain/zero/1.0/). https://quaternius.com. Walking, jogging, running and more, brought onto our own body.
- About 90 more moves such as waves, cheers, talking, sitting and dancing come from the motion library of Meshy (https://www.meshy.ai), under the owner's own plan.

## Languages

- The translations were written with Claude and have not yet been read by native speakers.

## Made for this game

- Sound effects made in code with the `make_*.py` scripts in `tools/`. That covers the bells, the rides, the squirrels, the lions, the eagle, the food stops, the Mane Market, the people, the parking deck, the wind of the seasons, the stadium crowd and the errands.
- The march of the band (`tools/make_band.py`), the three songs of the singing contest and the five house bells (`tools/make_sing.py`). Our own tunes, written and played in code. No recording and no known tune was used.
- The Greek Row houses, their names, letters and crests, the band, its uniforms and the crowd pictures. All made up for this game. They stand for no real chapter.
- Downtown: the shops with their names and signs, the murals, the banners and the paw prints, drawn in code. The shop names are made up, all but one: Karen's Corner keeps its real name. Its lettering and its dragonfly are our own.
- The Renaissance fair and its joust. The dance (`tools/make_fair.py`) and the notes of the paws (`tools/make_paw_sounds.py`) are our own, played in code.
- The man with the sign, his 24 signs (`tools/make_sign_man.py`) and his two sounds (`tools/make_sign_man_sounds.py`), made in code. The letters of the signs come from Lilita One and Chewy, see Font.
- The start screen drawn in code.
- The two pictures of the opening story made with Google's Gemini image model.
- Icon picture and look sketches made with Google's Gemini image model. The icon was then resized and its ground settled to one color. The one color icon is cut from the same picture.
- First Friday: the stalls, the poster and the six chalk drawings (`tools/make_chalk.py`), our own shapes. The slow tune of the three musicians and the sounds of the chalk (`tools/make_friday_tune.py`) are our own, played in code. No real artist, shop or sponsor is in it.
- The tunes somebody practices in the Music Building (`tools/make_practice.py`), the sounds of the baseball field (`tools/make_field_sounds.py`) and the crickets of the night (`tools/make_night_sounds.py`). Our own, made in code.
- The fireworks at night, their paw and the two boxes: our own shapes. The whistle, the thumps and the crackle (`tools/make_firework_sounds.py`) are our own, made in code.
- The new rooms of 0.19.0: the three tunes and the squeaks of the silent disco (`tools/make_disco_sounds.py`), the sounds of Norton (`tools/make_n19_sounds.py`), of the Lion's Den (`tools/make_g19_sounds.py`), the tuba of the odd jobs (`tools/make_odd_sounds.py`), of the library, of the ice cream shop, of the student radio (`tools/make_radio_sounds.py`) and the line dance of international night (`tools/make_w19_sounds.py`). Our own, made in code.

## Tools

- Godot Engine 4.7. https://godotengine.org (MIT licence)
- The third-party parts of the engine, with their licences, are listed by the engine itself. The Android app also holds AndroidX, Kotlin and kotlinx.coroutines (Apache License 2.0).
- All these texts are in the game: Settings, Credits, Licences of the software (`scripts/licence_page.gd`).
