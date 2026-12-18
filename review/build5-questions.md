# Version 5: questions for Myriad before building

Version 5 = budget checker (zero-word baseline) + numbers and money as learnable village content (Amelia, Dec 18).
Revised Dec 18 after Amelia's research report (english-to-japanese-learning-research.md); report rules cited as R1 to R12.
Nothing below is built yet. Each item has a suggested default; Myriad confirms, corrects, or passes it to Amelia.

## A. Budget checker (no written spec yet)

My reading: an authoring tool that takes a piece of player-facing Japanese (an encounter line, a dictogloss passage)
and reports which words in it Amelia does not know yet, against a "known words" set that starts at zero.

1. What does it check? Suggested: any Japanese text I paste or author (encounters, dictogloss, second-reading).
2. Where do "known words" come from? Suggested: the words learned in her save (her real progress), with the zero baseline as the default when no save is loaded.
2b. When is a word "known"? R4 says a word isn't known until about 8 encounters across 3 contexts (cafe, letter, story). The game does not count encounters today. Suggested: version 5 starts counting encounters per word, and the checker shows two tiers: "met" (lesson done) and "known" (8+ encounters in 3+ contexts). The budget is measured against "known".
3. What is the budget? Suggested, from R9 and the report's 98% finding: stories and letters need at least 98% known words (at most 1 new word in 50); a single short line (a customer order) may have at most 1 new word. The report lists each unknown word and the percentage.
4. Do particles and grammar bits (は, を, が, です, ください) count as words against the budget? Suggested: yes, they count, and get taught like any other word.
5. Who uses it and where? Suggested: an authoring page (e.g. /budget.html) that I and Myriad use; not part of the game Amelia plays.

## B. Numbers and money

6. Word list. The report warns against teaching a tight category all at once (R6: 1 to 10 in one go is the classic bad case) and wants words met inside a frame (R2: 〜を ください, 〜は いくらですか). Suggested, in teaching order, spread over days, not one batch:
   - the shopping frame first: ください, いくら, えん, ひとつ, ふたつ, みっつ (R2; the report's Season 1 scope names "numbers with the 〜つ counter and money")
   - price numbers one or two at a time, each new one separated from the last: ひゃく (100), then いち, に, さん, ご, じゅう, せん (1,000), then the rest of 1 to 10 (よん, ろく, なな, はち, きゅう; し, しち, く accepted as alt readings)
   - おかね (money) and みせ (shop) as scene words
7. はち is both 8 and the bee already in the game. Suggested: both stay; the picture decides which one a lesson means.
8. How do numbers live in the village? Suggested: in the cafe that already exists (keyboard-hints). Customers start ordering with counts and prices, e.g. "パンを ふたつ ください". She serves the right number, then rings up the price on the register in kana, e.g. ひゃくえん. That is recall in the frame (R2, R5), not matching. A small market stall (みせ) also appears in the village with kana price tags built only from number words she knows.
9. How are prices written? Kana only means ひゃくえん, not ¥100 or 百円. Suggested: kana on the tag, with the digits (100) as the fading gloss, like the English and picture.
10. Counting: which counters? Suggested: only the ひとつ/ふたつ/みっつ set in version 5; others (～ほん, ～まい) later.
