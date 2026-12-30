# Bipo — Hebrew gameplay voice

These cues and the `score/` and `praise/` clips contain gameplay directions, introductions, encouragement and candy counts only. No letter names, example words or isolated speech sounds were recorded. The spoken directions end before the separate human-recorded examples.

Voice credit for all clips including `score/` and `praise/`: [Piper Hebrew — Noa (medium)](https://huggingface.co/thewh1teagle/piper-he-noa/tree/23f8e06909e9a1e562a50f99df63e3785451379a) by thewh1teagle, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Keep the credit with redistributed audio; it is also embedded in each MP3.

Generated locally with ONNX Runtime, Hebrew speaker 0, with sentence-specific pronunciation, pitch and timing. FFmpeg added subtle chorus and tremolo, then normalized each cue to approximately −18 LUFS. Mono MP3, 44.1 kHz, 128 kbps. No cloud speech service or voice model is needed for playback.

Durations in seconds (FFprobe):

- hello 2.02 · story 4.16 · suit 3.20 · launch 3.89
- fly 3.78 · tap 2.37 · find 1.02 · again 1.43
- yay 1.39 · wow 0.90 · turbo 1.22 · end 2.44
- draw 4.11 · map 2.23 · word 1.34 · race 3.76
- goal 1.90 · pick 2.06 · bonus 1.78

Additional gameplay cues (FFprobe seconds and scripts):

- `gates.mp3` 2.57 — אלון, גרור את החללית אל האות
- `through.mp3` 1.22 — טוס דרך האות
- `magnet.mp3` 1.66 — מגנט הממתקים הופעל!
- `rescue.mp3` 4.01 — החברים שלנו נלכדו בבועות! בוא נשחרר אותם!
- `bubble.mp3` 2.47 — גַּע בבועה עם האות (IPA `ɡˈaː babˌuʔˈa, ʔˈim hˌa ʔˈot`, pitch 1.105, length scale 1.53)
- `next.mp3` 3.08 — כל הכבוד אלון! בוא נטוס לכוכב הבא!
- `land.mp3` 2.06 — הגענו! כולם חופשיים!
- `saved.mp3` 1.26 — הצלת חבר!
- `stars.mp3` 1.84 — בוא נצייר בין הכוכבים!
- `listen.mp3` 1.79 — באיזו אות מתחילה המילה?

World directions (FFprobe seconds, pitch 1.12). Each describes what a tap does. Follow it with the separate human-recorded letter name.

- `race-track.mp3` 1.95 — כַּוֵּן אֶת הַמְּכוֹנִית אֶל הָאוֹת
- `kick.mp3` 1.96 — בְּעַט בַּכַּדּוּר אֶל הָאוֹת
- `bike.mp3` 2.53 — קְפֹץ עִם הָאוֹפַנַּיִם אֶל הָאוֹת
- `ocean.mp3` 2.16 — הַצֵּל אֶת הַחָבֵר עִם הָאוֹת
- `clouds.mp3` 2.03 — לְחַץ עַל הַטַּבַּעַת עִם הָאוֹת (pitch 1.115)
- `factory.mp3` 2.76 — בּוֹא נָכִין מַמְתָּק! בְּחַר אֶת הָאוֹת

The score clips use Hebrew masculine numerals for ממתקים. `earned-1` through `earned-29` are complete stage phrases, e.g. אלון, הרווחת שלושה עשר ממתקים! `total` says עכשיו יש לך. Numeric clips and `and-` variants form the cumulative count, with quiet edges shortened for joining. No speech model runs on the child's device.

The 21 `praise/` clips match the Hebrew captions in `src/coaching.ts`. `persist` and `retry` are reserved for successful retries, `better` and `progress` for improvement. Eleven action clips celebrate the current activity, for example `race` (איזו עקיפה!) and `soccer` (איזה גול!). Each clip lasts 1.00–1.85 seconds and follows the human-recorded answer. Captions appear only when the corresponding audio starts.

Navigation and audio-first play (same voice and license):

- `unlocked` — נפתח עולם חדש! followed by `to-<stop>` naming the actual destination: `race`, `soccer`, `bike`, `ocean`, `clouds`, `factory`, `canyon`, `lagoon`, `forge`. The same destination cues work on return visits.
- `locked` — העולם הזה עדיין נעול! followed by `left-1`–`left-9` with the remaining mission count · `arrow` — להמשיך, לחץ על הכפתור הצהוב!
- `learn` — לחץ על האות ותגיד איתי! · `initial` — באיזו אות מתחילה המילה?
- `jump`, `alien`, `steer` — jump, find the alien, or steer the ship, followed by the human letter name.
- `album`, `hidden`, `sweet0`–`sweet7` — opening the collection, an undiscovered candy, or the selected sweet.
