# English fade, Help!, and playtest fixes (rides with build 6)

Branch `playtest-fixes`, built on build 6 round 2 (bf5a3ac). Sheet: [P1](build6-sheetP1-english-fade-help.png).

## English fade (Amelia, Dec 18)
- Once a word is learned, its English no longer shows: the word card, Practice (all three steps), mending hints, the words-inside-a-word box (a part she knows loses its English, and the word's English explanation goes once it is learned), the parcel tag (shows the kana instead), and the dictionary result for her own word.
- English still shows for words she has not learned: the first meeting of a new word, a wrong pick that names an unlearned word, and the dictionary for new words.
- Practice step 3 now says "Now type its name." (with the picture) instead of "Now type it: well".
- Mending hint 1 used to be "It means …". For a learned word it now says how many kana the name has; later hints are unchanged (next letter, then Show me).
- Two helpers for everyone working in index.html: `gloss(id)` (the English, or '' once learned) and `ui(english, id)` (shows the word's kana instead of the English label once that word is learned). The mailbox header already uses it (ポスト).
- **Interface words (Amelia's extension):** only labels that match a word already in the game can switch today (ポスト, カフェ, みせ, えき, いけ…). Most menu and button words (Back, Close, Practice, Settings, town) have no learnable word yet. **For Myriad:** a list of interface words to teach, and how she learns them (letters? a "words of the game" set?), is needed before the rest of the interface can tilt.

## Help! (Amelia)
- A yellow **Help!** button sits beside the close button on every card and in the top bar of the village, so it is always one tap away. (It sits in those rows rather than floating, because a floating button covered answer choices and keyboard keys on a phone.)
- Tapping it pauses the game: all motion stops, speech stops, nothing in the game reacts to taps, and every bit of Japanese gets a dashed outline.
- Tapping any Japanese shows its English in a bubble: a thing in the village gives its word; a line the game writes (こんにちは！, とても さむいです。, はつおん、じょうず！…) gives the whole phrase; anything else is read word by word from the village's words plus the little words (が, です, ほしい, より…). A piece it cannot read says "(no translation yet)".
- "Back to the game" (in the pause banner) or Escape resumes.
- The button's label stays English on purpose: it is the safety valve.

## Playtest fixes (the parts the build 6 thread left to this one)
- **Mailbox:** unread letters first, finished ones last and marked "✓ done", new ones marked "new"; every letter has "Back to the mailbox".
- **Beat game:** the tap count shows under the drum, a Done button checks at once, and the automatic check waits 1.8 s (was 1.1 s) after the last tap.
- **Keyboard tip:** when a new word needs katakana, a dot mark or a small kana, one line under the field says how (for example "For パ, type ハ then ゜."). On-screen keyboard only.
- **Mic:** "Listening…" gives up kindly after 8 seconds.
- **"Put it back in the mailbox" copy:** I could not reproduce it on an ordinary village word. Every word with a home spot says "Put it back where it lives"; only the number words (which have no spot and really do live in the mailbox) and dictionary words say "mailbox". **For Myriad:** which word did T4 and T5 see it on?

## Last three playtest runs (T6, T9, T10): sheet [P2](build6-sheetP2-answer-box.png)
- **Stale answer box (top item):** every new card now opens with an empty answer. Swapping keyboards inside the same step still keeps what was typed. The shop's correct chip and Go shopping's word tiles fill the answer after the card opens, so they are unaffected.
- **Phone keyboard clear:** a small ✕ inside the field empties it.
- **Wrong answers get a voice:** in Mend, a new word's typing step and Practice, a wrong answer now shakes the answer box as well as giving the kind line. (In my runs Mend always showed its line. T10's silence matches a wrong *voice* answer, which threw an error when there was no answer box; that is fixed too.)
- **Say it:** the pill keeps its words; while listening it reads "🎤 Listening… (tap to stop)", then goes back to "🎤 Say it". A wrong try says "I heard …. Listen once more, then try again." Listening stops after 8 seconds.
- **Sun on the pond:** the sun, moon, stars, clouds, wind, snow and rain can only be placed in the sky now (no lower than the hills). The bird, butterfly and bee can still go anywhere.
- **"Good as new!" with the crack still showing:** not reproduced; after mending, the thing is whole in the village (P2, last frame). Parcel tags now show the kana once the word is learned (English fade).
- Everything else in the remainder (shop bubbles, pan on reload, Close warnings, shopping chips, scoring, Wanted list) is the build 6 thread's.

## P3: answering a letter means reading it (sheet [P3](build6-sheetP3-letter-answer.png))
Playtest: a letter could be answered without reading it, because the wanted thing's picture sat under the text and the button named the word.
- For a word she has **learned**, the picture under the letter is gone and the button says "I know this one. Show them!". It opens "Which one do they want?" with three pictures (the right one and two others), or "Write it instead" (the usual typing step). A wrong pick says "Not that one. Read the letter again, then try another." and greys that picture. No failure state, no limit on tries.
- For a word she has **not learned**, nothing changes: the picture stays as the clue and the button says "Learn X".
- Player-facing text for Myriad: "I know this one. Show them!", "Which one do they want?", "Write what they want.", "Not that one. Read the letter again, then try another.", "Pick the picture instead", "Write it instead", "That is it!".
