# Grammar step 1, for Myriad's review

*Lia approved the proposal's suggested first step on Dec 18 (7:24 PM PT): "I like this suggestion, yes". Built on branch `claude/project-thread-0ny9fe`, on top of the build 6 review branch (`claude/project-thread-wr5njl` at 066af58), so the build 6 work is in it but untouched. Nothing is live.*

Proposal: `review/grammar-proposal.md`. Sheets: G1 (little words from a letter), G2 (Tell the village), G3 (the koi performs) plus `grammar-G3-koi-swims.webm` (close-up, 6 s).

## What is in it

**Little words (Sheet G1).** が, です and ほしい, the three grammar bits the letters already use, are now learnable.
- In a letter they show a dotted underline. Tapping one opens its card: the kana, the letter's own line with the word highlighted, a one-line English hint, Hear it, Hear the line.
- Learning has both doors: pick the little word for the gap in the line (from three), then write the whole line.
- Once learned, the underline turns faint and solid, and opening a new letter counts an encounter for each little word in it, like nouns.
- Once a little word is *known* (8 encounters, 3 places), its English hint hides behind "What does it do?" (the per-word fade rule).
- A *Little words* shelf in the menu lists the ones she has learned; each opens its card with Practice.
- Little words never arrive as a thing, never appear in Look around, and never count as parcels or toward the word total.

**Tell the village (Sheets G2, G3).** On the word card of a koi, fish, duck or turtle that is swimming in the pond, a new button: *Tell こい something*.
- The first time, she meets およぎます in its scene ("こい is swimming. Here is how to say it"), then learns it through the same two doors.
- Then she builds the sentence from tiles (こい, が, を, およぎます) or types it. If が is not learned yet, the first Tell shows the model line once; after that, no model.
- Said right, the sheet closes and the koi does it: a quick lap of the pond with little hops and a ripple, and its bubble says こいが およぎます aloud.
- Nothing is marked wrong:
  - こいを およぎます: the koi looks puzzled (a ？ on its picture), the が tile glows, and the note says を is for the thing something is done to.
  - Verb first: the koi waits to hear who first; the note says the doing word comes last in Japanese.
  - こいは およぎます: accepted and performed, with "That works too! は is another little word. You will meet it in stories."
  - こい およぎます (no particle): performed, with a nudge to add が.
  - Other tries: the next needed tile glows, the keyboard hint ladder runs, and from the second try the line is shown.

**Budget checker.** `budget.html` now reads the little words from the game, so が, です, ほしい and およぎます count as met and known from her save the same way other words do. Unchanged for every other grammar bit.

## Readings I took (please check)

1. **を is not in this step.** The proposal's first step named が, を, です and ほしい, but を appears nowhere a player meets it yet (the shop drops it). It will come with the proposal's Step 2 (the shop says を). The を tile is in Tell only as the wrong choice.
2. **ます form** for what she says (およぎます), per the report's Rule 11. Proposal open question 1 still stands.
3. **Little words in Tell have no job pictures.** Following proposal question 6, a little word's job is only shown inside a line, never as a picture on its own.
4. **English hints** (player-facing text, please review): が "comes right after who is doing it, or who wants it"; です "a polite ending, a bit like 'it is'"; ほしい "wanted: 〜が ほしい means 'I want 〜'"; およぎます "swims (the polite way to say it)".
5. **Corrections in English notes.** The puzzled koi and glowing tile are in character; the one-line explanation is in English, because she does not yet have the Japanese to read it.
6. **は and the bare sentence are performed, not corrected**, since both are real Japanese. Only が counts as practice of が.
7. **Names** *Little words* and *Tell こい something* are placeholders for Amelia.
8. **No sw.js bump.** This rides on build 6 (jv-build6-0); the version gets bumped when whichever ships second goes live.

## Not changed
No art was redrawn. The shop, letters' wording, mail timing and every v5/build 6 feature are as they were.
