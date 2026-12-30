# Hebrew word openings

These are excerpts of natural speech, not letter names or isolated consonants. Play each alongside its whole word. In particular, אַ is the opening vowel in אַרְיֵה, not a fixed sound of א or a claim about a glottal stop.

## Attribution and license

Spoken and recorded by [Buffer](https://he.wikipedia.org/wiki/User:Buffer) for Lingua Libre. The Wikimedia Commons originals, the local [word adaptations](sources.md) and these excerpts are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Retain the credits, source and license links and change notices when sharing; distribute adaptations under the same license.

- `bet-sound.mp3` — בָּ from `banana.mp3`, בָּנָנָה. [LL-Q9288 (heb)-Buffer-בננה.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/110839565).
- `gimel-sound.mp3` — גָּ from `gamal.mp3`, גָּמָל. [LL-Q9288 (heb)-Buffer-גמל.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/110839140).
- `alef-sound.mp3` — אַ from `arye.mp3`, אַרְיֵה. [LL-Q9288 (heb)-Buffer-אריה.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/110839434).
- `dalet-sound.mp3` — דָּ from `dag.mp3`, דָּג. [LL-Q9288 (heb)-Buffer-דג.wav](https://commons.wikimedia.org/wiki/Special:Redirect/page/110839356).

## Changes and boundary checks

The local words had already been trimmed, edge-faded, loudness-normalized and encoded as mono MP3. Times below are milliseconds from the start of each **decoded local word**, including its quiet lead-in. Short-window spectra and band energies guided the cuts. FFmpeg applied a half-cosine fade to silence, appended 60 ms of silence and encoded each excerpt as 44.1 kHz mono MP3 at 192 kb/s. No synthesis, pitch change, stretching or repeated speech.

- **בָּ:** Kept 0–142 ms, fading from 133 ms. Voicing starts around 67 ms. The vowel is clear around 94–134 ms, then energy shifts below 450 Hz into the /n/ murmur around 145 ms.
- **גָּ:** Kept 0–121 ms, fading from 113 ms. The release around 66 ms precedes a very brief voiced vowel around 93–118 ms. Low frequencies dominate as /m/ begins around 122–126 ms. Extending the clip would include the nasal.
- **אַ:** Kept 0–140 ms, fading from 122 ms. The opening around 60 ms leads into a stable vowel region around 80–130 ms. The cut precedes the more pronounced shift toward ר around 150–170 ms. There is no silent gap marking an exact boundary.
- **דָּ:** Kept 0–275 ms, fading from 242 ms. Voicing starts near 60 ms, with a /d/ release around 150–160 ms and a clear /a/ from about 165 ms. The cut precedes the drop in vowel energy around 290–310 ms and the final /ɡ/ release near 400 ms.

Decoded outputs had no clipping; peaks from 2 ms past each cut onward were below −70 dBFS. These are acoustic checks, not native-listener approval. Some influence from the next consonant is natural. Before using with learners, have a native Hebrew speaker confirm recognizability, especially for גָּ: its vowel lasts only about 25 ms. For slow, standalone teaching examples, use dedicated human recordings.
