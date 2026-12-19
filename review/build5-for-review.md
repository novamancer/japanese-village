# Version 5 (numbers and money): for Myriad's review

Amelia, Dec 18: build money and numbers first, then ship version 5 with everything together. Nothing ships before that.
Branch `build-5`, stacked on `keyboard-hints`. sw.js is jv-build5-0. Myriad passed sheets M1 to M4 and confirmed every default in build5-questions.md (Dec 18). The budget checker is now built to those answers (sheet M5).

Myriad hasn't answered build5-questions.md yet, so this pass uses the suggested answers from that file. Every reading taken is listed below so each can be overruled.

## Sheets
- **M1** `build5-sheetM1-word-cards.png`: the 20 new word cards (picture, kana, fading gloss).
- **M2** `build5-sheetM2-market.png`: the market corner in the village, early and complete.
- **M3** `build5-sheetM3-shop-game.png`: the shop game (she is the shopkeeper), step by step.
- **M4** `build5-sheetM4-go-shopping.png`: Go shopping (she is the customer), step by step.

## Words (21)
Shopping frame: みせ shop, ください please (give me), ひとつ / ふたつ / みっつ one / two / three (things), えん yen, いくら how much?, おかね money.
Numbers (gloss is the digits): ひゃく 100, いち 1, に 2, さん 3, ご 5, じゅう 10, せん 1,000, まん 10,000 (Amelia: include the ¥10,000 bill), よん 4 (し also accepted), ろく 6, なな 7 (しち also accepted), はち 8, きゅう 9 (く also accepted).

## Readings taken (please confirm or overrule)
1. **Numbers come two at a time.** "Learn a new word" shows only the next two unlearned numbers, in the order above, never all twelve at once (report R6). The frame words are always shown.
2. **Where they live:** a market corner left of the station, x -800 to -600, which widens the village again. The shop stall, a ください hand, a price tag, a purse, a coin, and apple crates for ひとつ / ふたつ / みっつ. Numbers are flags on a bunting line over the market.
3. **The はち clash:** the bee and 8 are separate words with the same kana. The picture tells them apart; a match question never offers both.
4. **The shop game opens from the stall** (tap みせ, then "Open the shop"). It needs ください and at least one counter word; until then it shows those words to learn (frame 1).
5. **Order line:** `{thing} {count} ください`, for example あめ ひとつ ください, with no を. を isn't a game word yet (question 4 in build5-questions.md). The things sold are words she knows from パン, たまご, にんじん, ぎゅうにゅう, あめ (candy), はな and さかな.
6. **Count step:** she taps that many things across the counter. A wrong count gets the number spoken again, never a fail.
7. **Price step:** the price shows in digits (¥300), and she writes it in kana on the village keyboard (both doors: three kana choices sit under the field). Prices use only number words she knows: one digit times じゅう, ひゃく or せん. Hundreds come first so prices stay believable.
8. **Sound changes are told, not hidden:** when the joined reading differs, a line explains it, for example "さんひゃく sounds like さんびゃく when they join". Readings used: さんびゃく, ろっぴゃく, はっぴゃく, さんぜん, はっせん, and せん for 1,000 (いっせん also accepted).
9. **Serving at the shop counts toward that customer's hearts**, the same as the cafe.
10. **New player-facing English:** the arrival lines ("A little shop opened past the station!", "A number flag joined the shop bunting!", and others), the shop prompts in M3, and "Learn えん and a number like ひゃく to ring up prices".
11. **Go shopping (added after Myriad's "keep building"):** she is the customer, as she will be in Japan. Her list shows pictures only (thing × count), so she has to produce `{thing} {count} ください`. She can type it, or tap word tiles to build it (the pick door). を is accepted but not required. The shopkeeper greets her with いらっしゃいませ and thanks her with ありがとうございました. Both are heard as set phrases with an English note, never asked of her (R11).
12. **Paying is listening:** the price is spoken (ごひゃくえんです) and not shown. After two misses the words and digits appear. She pays from all six real coins (¥1, ¥5, ¥10, ¥50, ¥100, ¥500), drawn at their real relative sizes with holes in the ¥5 and ¥50, plus the ¥1,000 and ¥10,000 bills (Amelia, Dec 18). The ¥2,000 and ¥5,000 bills are left out until Amelia says otherwise.
13. **まん prices** always need a digit word (いちまん, not まん), so ¥10,000 only comes up once she knows いち.

## Budget checker (sheet M5): built to Myriad's confirmed answers

- **Page:** `budget.html` (on the site after rollout, at /japanese-village/budget.html). It's an authoring page that isn't linked from the game and isn't cached for offline play.
- **Whose words:** zero baseline (default), Amelia's save on this device, or a village backup file (from Settings, "Back up my towns"). The town can be chosen.
- **Two tiers:** met (lesson done) and known (8+ encounters in 3+ different places). Only known words count.
- **Rule:** a short line (one sentence, up to 12 words) may have at most 1 word that isn't known. Stories and letters need at least 98% known. The rule can also be picked by hand.
- **Particles and grammar bits count as words.** The game doesn't teach them yet, so they always show as new and say so.
- **Price words:** compounds like さんびゃくえん count as the number words inside them.
- **Word list:** read straight from index.html, so the page and the game never drift apart. Words that aren't in the game are glossed from the game's own dictionary.
- **Known limit:** conjugated verbs (かいました) can split oddly, because the dictionary has plain forms. Spaces between words fix it.

## Encounter counting (new in the game, no visible change)
Each meeting with a learned word is counted per town, along with where it happened: lesson, practice, mend, letter (the wanted word and the sender), shop, shopping, the beat game's tap step, and the rhyme game. Words Amelia learned before version 5 start with no encounters. They are "met" right away and become "known" as she meets them again. Nothing is shown to her; only the budget checker reads it. Save field: `S.enc`.

## Follow-up after launch: budget checker glosses (Myriad's M5 nits)
- A kana spelling with several dictionary meanings now takes the most common word: きょう is 今日 (today), not 京.
- When ます, ました, ません, ませんでした or たい follows, a verb's polite stem is recognised: かいました is かい (stem of 買う, to buy) + ました, and たべます is たべ (食べる) + ます.
- The meaning column shows the dictionary word's kanji next to the English, so the sense is clear to authors (for example 今日 · today). It's an authoring page, so it isn't kana-only.
- budget.html isn't cached for offline play, so this needs no sw.js bump.
