# Hebrew examples and word openings: ה–י

These are human Hebrew recordings from [Lingua Libre](https://lingualibre.org/) via Wikimedia Commons. Each `-sound` is the opening consonant and vowel of the **same take** as its `-word`, not a letter name, isolated consonant or synthesized voice. In particular, הַ is only the beginning of the one-syllable word הַר.

## Sources and rights

**[CC BY-SA 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/)** applies to the five originals below and both MP3 adaptations of each. Keep the speaker/recorder credits, original links, license and change notice when distributing. Share further adaptations under the same or a compatible license.

Spoken and recorded by [Buffer](https://he.wikipedia.org/wiki/User:Buffer), 8 October 2021:

- `he-word.mp3` — הַר (har, mountain); `he-sound.mp3` — הַ /ha/. [LL-Q9288 (heb)-Buffer-הר.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/110839494).
- `vav-word.mp3` — וֶרֶד (vered, rose); `vav-sound.mp3` — וֶ /ve/. [LL-Q9288 (heb)-Buffer-ורד.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/110839054).
- `tet-word.mp3` — טֶלֶפוֹן (telefon, telephone); `tet-sound.mp3` — טֶ /te/. [LL-Q9288 (heb)-Buffer-טלפון.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/110839660).
- `yod-word.mp3` — יָרֵחַ (yareakh, moon); `yod-sound.mp3` — יָ /ja/. [LL-Q9288 (heb)-Buffer-ירח.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/110839090).

Spoken and recorded by Yuvalyan, 14 February 2026:

- `zayin-word.mp3` — זֶבְּרָה (zebra); `zayin-sound.mp3` — זֶ /ze/. [LL-Q9288 (heb)-Yuvalyan-זברה.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/184015480).

**[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)** applies to the following original and both edits. Spoken and recorded by [Uziel302](https://commons.wikimedia.org/wiki/User:Uziel302), 8 October 2022:

- `het-word.mp3` — חָתוּל (khatul, cat); `het-sound.mp3` — חָ /χa/. [LL-Q9288 (heb)-Uziel302-חָתוּל.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/123924376).

## Edits and boundaries

Inputs were Wikimedia's MP3 playback versions of the linked WAV recordings. FFmpeg trimmed quiet edges, applied 10 ms in / 25 ms out half-cosine fades and normalized each word with constant gain toward −18 LUFS, constrained by peak headroom. The opening used the same source, start and gain, with a separate half-cosine fade before the next consonant and 60 ms of silence appended. Both were encoded directly from the source to 44.1 kHz mono MP3 (128 kb/s word, 192 kb/s opening). No pitch or speed change, looping or added speech.

Times are in milliseconds from the beginning of each **decoded Wikimedia MP3**, not the local word. The first interval is the full-word trim; the second is the opening's fade to silence. Boundaries were estimated from short-window spectra, periodicity and changes in band energy.

- **הַ** — 130–710; fade 366–398. Breath noise from about 190, then a strong /a/ from 275. Cut before energy shifts down toward final ר around 420–440.
- **וֶ** — 130–803; fade 392–419. Voiced friction leads into /e/ around 320. Fade as the first vowel weakens, before the energy minimum around 475 and subsequent second vowel.
- **זֶ** — 50–740; fade 326–346. Voiced sibilance from about 115, then /e/ from 245. Cut as the vowel drops into the ב closure, well before its release around 425.
- **חָ** — 155–850; fade 354–380. Friction from about 215, then a short vowel strongest around 325–355. The ת release follows near 440. This take has a clearer vowel than [Buffer's alternative](https://commons.wikimedia.org/wiki/Special:Redirect/page/110839346).
- **טֶ** — 190–923; fade 340–354. The ט burst around 255 precedes /e/ around 285–345. The vowel loses energy sharply as ל begins around 355.
- **יָ** — 160–850; fade 338–360. The glide around 260 moves into a vowel by 300–320. Cut at the dip before the transition through ר and the stronger next vowel around 400.

## Verification and limits

Commons identifies the speakers, Hebrew transcription and rights. Buffer declares Hebrew as a native language; no such declaration was verified for Yuvalyan or Uziel302. Wiktionary uses the exact Buffer recordings for [הר](https://fr.wiktionary.org/wiki/הר), [ורד](https://en.wiktionary.org/wiki/ורד#Hebrew), [טלפון](https://fr.wiktionary.org/wiki/טלפון) and [ירח](https://en.wiktionary.org/wiki/ירח#Hebrew). For [זברה](https://en.wiktionary.org/wiki/זברה#Hebrew) and [חתול](https://en.wiktionary.org/wiki/חתול#Hebrew), Wiktionary was a pronunciation reference, not the source of these takes.

All twelve files decoded successfully with embedded artist, license, source and edit notes. True peaks were at most −1.9 dBTP. Whole words measured −18.4 to −20.7 LUFS; טֶלֶפוֹן was the quietest. The openings are shorter than the 400 ms loudness measurement window. Decoded openings correlated above 0.999 with the corresponding word before the fade, with peaks below −69 dBFS from 2 ms after the cut onward.

These are acoustic checks, not native-listener approval. Natural transitions are continuous, especially before ר. Check the short חָ and יָ openings with a native Hebrew listener before using them as stand-alone teaching cues.
