# Credits

## Theme art (assets/theme)

| File | Source |
|---|---|
| santa-dragons.svg | Santa's sleigh pulled by dragons, Adobe Stock #264850545 (licensed asset). Converted from the EPS/.ai file and recolored. Covered by the Adobe Stock license: don't redistribute the file on its own. |
| fellowship.jpg | Artwork from the Drop "Lord of the Rings" Fellowship desk mat, desaturated and denoised. Not openly licensed: used only for private use, don't publish it. |
| corner-*.svg, divider.svg | Hand-drawn. |

## Font (assets/fonts)

AlcarinTengwar-Bold.woff2: [Alcarin Tengwar](https://github.com/Tosche/Alcarin-Tengwar) by Toshi Omagari, SIL Open Font License 1.1 (see fonts/AlcarinTengwar-OFL.txt).

Cirth runes: shapes from [JordanMajd/cirth](https://github.com/JordanMajd/cirth), MIT License (see fonts/Cirth-runes-MIT-LICENSE.txt), inlined as an SVG sprite in main.html.

The banner alternates "Merry Christmas · Happy Holidays" in Elvish (Tengwar, following Tolkien's English mode) and Dwarvish (Cirth, Angerthas Moria values, spelled by sound: m-e-r-i k-r-i-s-t-m-a-s, h-a-p-i h-o-l-i-d-a-y-s).

## Sound (assets/sounds)

| File | Source |
|---|---|
| anthem.m4a | The Star-Spangled Banner by the United States Navy Band, last line only. Public domain (work of the U.S. federal government), via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:%22The_Star-Spangled_Banner%22_performed_by_the_United_States_Navy_Band.mp3). |
| drumroll.mp3 | [Freesound 191718](https://freesound.org/s/191718/), CC0 |
| click.mp3 | [Freesound 256116](https://freesound.org/s/256116/), CC0 |
| dice.mp3 | [Freesound 353975](https://freesound.org/s/353975/), CC0 |
| chosen.mp3 | [Fantasy Achievement Unlock - Magical Stinger](https://freesound.org/people/TommasoMotteran/sounds/859080/) by Tommaso Motteran, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): credit required |
| key.mp3 | [Magical UI Selection Stinger - Mysterious Fantasy Game SFX](https://freesound.org/people/TommasoMotteran/sounds/875968/) by Tommaso Motteran, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): credit required |
| steal.mp3 | [Sacred Rune Lock 02 - Arcane Seal Activation](https://freesound.org/people/TommasoMotteran/sounds/854670/) by Tommaso Motteran, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): credit required |
| rollmiss.mp3 | [Failed Quest Stinger 01 - Dark Dissonant Orchestra](https://freesound.org/people/TommasoMotteran/sounds/858212/) by Tommaso Motteran, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): credit required |
| fireworks.m4a | [Freesound 254836](https://freesound.org/s/254836/), CC0, 20 seconds edited to loop |

main.html plays them from sounds.js. After changing a file here, run `python3 assets/sounds/pack.py`. The remaining sounds are synthesized in main.html.

## Music (assets/music)

| File | Source |
|---|---|
| carol-of-the-bells.m4a | [Carol of the Bells (Celtic Version)](https://creatorchords.com/music/carol-of-the-bells-celtic-version/) by Alexander Nakarada, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): credit required. Converted from MP3 to a smaller AAC file. |
| god-rest-ye-merry-celtishmen.m4a | [God Rest Ye Merry Celtishmen](https://creatorchords.com/music/god-rest-ye-merry-celtishmen/) by Alexander Nakarada, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): credit required. Converted to AAC. |
| christmas-theme-1.m4a | [Christmas Theme 1](https://creatorchords.com/music/christmas-theme-1/) by Alexander Nakarada, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): credit required. Converted to AAC, with the silence at the end trimmed so it loops. Plays on the home screen. |
| deck-the-halls.m4a | Deck the Halls, from [Bardcore Christmas Music](https://commons.wikimedia.org/wiki/File:Bardcore_Christmas_Music_-_Copyright_Free_Music.opus) by [PGN Music](https://pgnmusic.com), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/): credit required. Cut from the full recording (1:31 to 4:16), with short fades added, and converted to AAC. |
| twelve-days-of-christmas.m4a | 12 Days of Christmas, from the same PGN Music recording as Deck the Halls, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/): credit required. Cut from the full recording (13:39 to 15:29), with short fades added, and converted to AAC. |

To add a track, put it here, list it in `SONGS` in main.html, and credit it in the footer.
