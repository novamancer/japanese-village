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
