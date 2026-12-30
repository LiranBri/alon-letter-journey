# Hebrew example words and openings: כ–ע

Human speech recorded for Lingua Libre. Each `-sound.mp3` is the opening of the matching `-word.mp3` performance, not an isolated consonant or a letter name. In the one-syllable words נֵר and סוּס, the opening omits the final consonant. עַ is the opening vowel of עַיִן, not a fixed sound assigned to ע.

## Credits and licenses

[Buffer](https://he.wikipedia.org/wiki/User:Buffer) spoke and recorded these five words. The Wikimedia Commons recordings and both local adaptations of each are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Keep the attribution, source links, license and change notices when sharing. Share adaptations under the same license.

- `kaf-word.mp3`, `kaf-sound.mp3` — כֶּלֶב (dog), כֶּ /ke/. [LL-Q9288 (heb)-Buffer-כלב.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/110839405) · [dictionary](https://pl.wiktionary.org/wiki/כלב)
- `mem-word.mp3`, `mem-sound.mp3` — מְכוֹנִית (car), מְ /me/ in this word. [LL-Q9288 (heb)-Buffer-מכונית.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/110839076) · [dictionary](https://pl.wiktionary.org/wiki/מכונית)
- `nun-word.mp3`, `nun-sound.mp3` — נֵר (candle), נֵ /ne/. [LL-Q9288 (heb)-Buffer-נר.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/110839581) · [dictionary](https://pl.wiktionary.org/wiki/נר)
- `samekh-word.mp3`, `samekh-sound.mp3` — סוּס (horse), סוּ /su/. [LL-Q9288 (heb)-Buffer-סוס.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/110839645) · [dictionary](https://pl.wiktionary.org/wiki/סוס)
- `ayin-word.mp3`, `ayin-sound.mp3` — עַיִן (eye), עַ /a/. [LL-Q9288 (heb)-Buffer-עין.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/110839779) · [dictionary](https://pl.wiktionary.org/wiki/עין)

Uziel302 spoke and recorded the sixth word. The original and both local adaptations are dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

- `lamed-word.mp3`, `lamed-sound.mp3` — לִימוֹן (lemon), לִי /li/. [LL-Q9288 (heb)-Uziel302-לימון.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/123922095) · [dictionary](https://en.wiktionary.org/wiki/לימון#Hebrew)

## Processing and verification

Checked the language, transcription, speaker, recorder and license on each Commons page and matched the exact filename in the linked Wiktionary entry. Used the original WAVs for כ, ל, מ, נ and Commons' Ogg Vorbis versions of the listed recordings for ס, ע. FFmpeg trimmed outer silence, applied half-cosine edge fades, normalized each word and its opening together and encoded 44.1 kHz mono MP3 at 192 kb/s. The ע pair also received peak limiting. No synthesis, repetition, speed or pitch changes.

Times below are milliseconds from the beginning of each decoded **source**, not the local MP3. Each opening starts at the same point as its word, fades over the indicated interval, then has 60 ms of silence. Short-window spectra and band energies guided the cuts.

- **כ:** Word 200–810, opening fade 380–396. The /k/ release around 260 precedes the vowel around 330–390. Energy shifts lower toward /l/ around 395.
- **ל:** Word 180–930, fade 357–375. Upper vowel harmonics weaken around 370 as the nasal /m/ takes over.
- **מ:** Word 250–990, fade 362–373. Voicing begins around 310; the brief vowel is clearest around 335–360. Frication strengthens around 375–385. Only about 60 ms of speech is available before it.
- **נ:** Word 235–820, fade 513–546. The nasal gives way to the vowel around 405. Higher resonances start falling toward the final ר around 540–570.
- **ס:** Word 164–928, fade 508–533. The first /s/ gives way to voicing around 405; the second /s/ grows around 540–550.
- **ע:** Word 188–875, fade 343–365. A strong /a/ around 285–345 precedes a gradual upward resonance shift into the glide. There is no silent boundary.

All 12 decoded files were free of clipping (true peaks at or below −1.7 dBTP). Whole words measured −19.7 to −18.2 LUFS. Every opening matched the corresponding decoded word before its fade (waveform correlation above 0.9999), with peaks below −76 dBFS from 2 ms after the cut. These are acoustic and metadata checks, not a native listener's approval. In particular, check the very short מְ with a Hebrew speaker before using it as a standalone teaching cue.
