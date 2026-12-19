# Build 7: for review (Myriad)

> **For Myriad: build 7 SHIPPED LIVE on Dec 18 2026 at 11:40 PM PT, on Lia's word, before your review** (main = 58eedb7, sw jv-build7-0; live checks 25 of 25, 0 errors). Every sheet below (C1 to C20, plus the C18 clip) still wants your review. Anything you flag will ship as a follow-up fix. Questions 1 to 8 are still open.


Branch: claude/project-thread-wr5njl, which starts from live main c963888 (build 6.1).

## Colours are words (Lia, Dec 18 10 PM and 10:12 PM)

Lia's words: "Let's have that we have to add color as a word", "color/s", and "Let's have all of the colors in a learn a new word section just like we have all the other learning new word sections. I don't want it to be impossible to get our colors."

What's built, sheets C1 (art) and C2 (in play):

1. **New words, twelve in all.** いろ (color), しろ, くろ, はいいろ, ちゃいろ, ピンク, あか, オレンジ, きいろ, みどり, みずいろ, むらさき. (くろ, はいいろ and ちゃいろ came in round 2, for fur colours.) ピンク and オレンジ are katakana; the hiragana spellings ぴんく and おれんじ are accepted too, like other loanwords. Glosses: color, white, black, gray, brown, pink, red, orange (the color), yellow, green, light blue (water color), purple.
2. **They live in a "Colors" section of Learn a new word**, with all nine open from the start, like any other section (C2 frame 1). Nothing is locked behind anything else.
3. **いろ opens Recolor.** Before いろ is learned, a building's card has no Recolor button, only the line "Learn いろ (color) to recolor it." (C2 frame 3). Learning いろ places a painter's palette on the town street: "A painter's palette appeared! Tap a building to recolor it."
4. **Each colour learned joins the Recolor swatches.** Cream (the building's own base) is always there. A colour learned before いろ still arrives as a paint pot: "A pot of red paint! Learn いろ (color) and you can paint with it." (C2 frame 2). After いろ, the line is "…Now you can recolor with it."
5. **Swatches show kana**, six to a row so labels never touch (C2 frames 4 and 5). Using a swatch counts as an encounter with that colour word (context "recolor").
6. **Paint pots line up along the town street** below the palette, each in a fixed spot so the row fills in as she learns (C2 frame 6).
7. **Letters and residents don't ask for colours yet.** They're held out of wishes and out of これ、なに？ until colours have a natural asker.

## Existing saves

Amelia's buildings keep any colours already painted. Recolor itself waits until she learns いろ, which is one word away in the Colors section. If you'd rather existing saves keep Recolor open, it's a one-line change.

## Questions for Myriad

- Is みずいろ right for the light blue swatch, rather than あお? I used みずいろ because the swatch is a pale sky blue. あお could be added as a tenth colour with a deeper blue.
- くろ is a soft charcoal (#5f5b59) so faces still read; on a black cat the eyes are still a little dim (C7). Darker or lighter?

## Round 2 (Dec 18, about 10:15 to 10:30 PM): Lia's newer asks

**C3: おかね redrawn.** Lia: "I thought it was maybe a bowl of guacamole… it should look like a kiss lock bag with a coin above it." Now a pink kiss-lock purse (がまぐち style) with a gold ¥ coin above it.

**C4: the dropped coin purse.** Lia: "someone dropped their coin purse, return it to town!" and a reward when it's moved into town.
- Only the very first おかね does this. It lands in the meadow past the station, not at the shop. Saves that already have おかね are untouched.
- Arrival: "Someone dropped their coin purse! Return it to town." with 「だれかが おかねを おとしました！ まちに とどけて ください。」
- The bar says: "Take it to the middle of town, by the いど." The well is the one place every village has, so "town" means the middle of town there. (A brand-new village has no town street yet.)
- Dropping it within a short walk of the well opens a thank-you card from おんなの ひと (or おんなの こ, or "Someone in town" if neither lives there yet): 「ありがとう！」, "You found my coin purse! Here's a little thank-you.", 「さいふを みつけて くれて ありがとう！ これは おれいです。」, +¥500 to the wallet.
- Lia sees this as a gentle way into grammar. The Japanese lines model を, に, ください and これは, in line with the grammar proposal (は only in fixed frames). Please check the wording. さいふ is used there but isn't taught yet.

**C5: Japanese under English flavour lines.** Lia: "When we say stuff like the rain cloud looks settled in, let's make sure we have those words in Japanese below as well or as close approximation as possible."
- Every arrival line (all 102 in ARRIVE_JA), plus the add-ons (pond, rumor, mystery parcel, paint), "Settled in" (ここに おちつきました。), "Good as new!" (げんきに なりました！), "Nice practice!" (よく できました！), letters arriving, a paused town, and every welcome-back line.
- They're shown smaller and softer, under the English, broken only at spaces. Toasts with a Japanese line stay up 4.8 s instead of 3.2 s.
- Instructions and buttons stay English for now (that's the English-fade and interface-word work).
- Please read the whole list in ARRIVE_JA. These are my approximations, aimed at natural, simple Japanese.

**C5: katakana keyboard.** Lia: "If a word is supposed to be written in katakana then make sure that we open the keyboard in katakana." This covers the lesson, Mend, letters (write mode), residents asking, and Go shopping (by the first item). The tip now reads "This word is in katakana, so the keys are in カタカナ."

**C6, C7: coats and the mailbox.** Lia: "can we have a variety of colors of dog and cat… a variety of colors of all of the animals" and "I want to be able to move and recolor the mailbox."
- All 23 animals get Recolor (once いろ is learned), with one "Color" row. The main colour follows the swatch, and darker markings (ears, stripes, mane, shell) follow a darker shade of it. Eyes, blush, beaks and collars keep their own colours.
- The mailbox gets Move it and Recolor at the bottom of its mail screen, plus "Put it back in the middle of town". **Note:** Amelia earlier asked for the mailbox back at the centre of the screen. Moving it is Lia's call now, and the default spot is unchanged.
- New colour words くろ, はいいろ, ちゃいろ (for fur), with their own paint pots.

## Round 3 (Dec 18, about 11 PM): inside the cafe (Lia: "start rolling up the next iteration")

Built from Amelia's interiors direction ("a building starts mostly empty inside; she spawns its things by their words; a note or staff member names what the shop needs") and Myriad's interiors research (kissaten section). Sheets C8 (art) and C9 (in play).

- **Go inside the cafe** (on the カフェ card) now opens the room: back wall, window, door with a bell, wainscot and wood floor. At first it holds only the owner.
- **The owner asks for one thing at a time**, in Japanese with the English under it. Every ask ends 〜が ほしいです (grammar step 1's ほしい, met over and over in one frame): カウンター → コーヒー → いす → テーブル → メニュー → ランプ → レジ → ショーケース → おしぼり. A button under the ask starts that word's lesson, and the thing pops into its spot in the room when she learns it. Finishing all nine: 「すてきな カフェに なりました！ ありがとう！」
- **Nine new words**, home "cafe". They live in the room, not the village. Tapping one opens its card ("In your cafe", with no Move it and a Back inside the cafe button), and a worn one fades in the room and is mended there. They also appear in a new "In the cafe" section of Learn a new word once カフェ exists. Letters and residents don't ask for them.
- **Style: kissaten** (dark wood, red velour seats, amber glass lamp, food-sample case and register by the door), following the research's advice to pick one style per room. The modern-chain loop could be a second room later.
- **Nothing is lost:** the kana counter, rhyme game and beat game are one tap away from the room ("Kana refresher" until the counter exists, then "The kana counter").
- The owner isn't a word yet. マスター could become one when customers start calling him.

Questions for Myriad:
- Is the order of asks right? I put the counter and coffee first, since that's what a kissaten is.
- メニュー is also on your interface-word list. Learning it here could switch the Menu button's label to kana once it's known.

## Round 3b: the microphone (Lia: "I'm not saying that the microphone works yet")

Most likely cause: inside an app's built-in browser (Android WebView, such as a link opened from inside another app), speech recognition exists but gets refused. Chrome itself supports it.
- When the mic fails, the note now says why: blocked, the app's browser won't allow it, no microphone, no internet, or Japanese not installed. In an Android app browser it adds an "Open the game in Chrome" link (an Android intent link).
- If nothing starts within 8 seconds, the note says so instead of hanging.
- Menu → For testing → **Check the microphone**: say ねこ to test, plus a plain read-out (speech recognition yes/no, app browser yes/no, Android yes/no, last problem).
- **Build plan:** working speech input is now a tracked item. Once we know her setup from the mic check: if Chrome works, the in-app fix is the link; if Chrome fails too, the fallback is a recording-free "say it aloud, then tap ✓" self-check, which keeps the speaking practice without recognition.

## Round 3c (Dec 18, about 10:45 to 10:55 PM): Lia's playtest notes

- **Tap a word to hear it (C10).** Lia: "it's forcing me to sound out the letters… however I'm not verifying that I'm sounding them out correctly." Every word in a letter is now tappable. A tapped word glows and is said aloud, split at the spaces and punctuation, so のうか and が are separate taps. The café owner's lines, welcome-back Japanese lines and kana-only rumors work the same way. While Help! is on, a tap translates instead.
- **Kept letters (C10).** Lia: "we can't just have a never stacking number of letters." The mailbox shows only new or unfinished letters up front. Finished letters go into one "Kept letters" bundle with the senders' faces on it. It opens to a list by sender (most letters first), then that sender's envelopes, newest first. Nothing is deleted.
- **Placing draws in front (C11).** Lia: "I always want the placing object to be the most forward in the layer." Whatever she places is drawn in front of everything and stays there; each new placement goes on top of the last. Exceptions: the pond, river, sea and mountain stay part of the ground, so the pond can't cover its fish.
- **Microphone (C11).** Already live in 6.2 (Lia approved): see round 3b.

## Round 4 (Dec 18, late): the menu and customers who don't eat meat, plus Lia's playtest notes

Sheets: **C12** (dish art), **C13** (food art), **C14** (the menu), **C15** (customers who don't eat meat), **C16** and **C17** (look creator; ticket letter).

### The menu (gap map, build 7)
- Once the room's nine things are in, the owner asks for the menu, one ask at a time, always 〜が ほしいです: サンドイッチ → ハム → にく → ツナサンド → ナポリタン → カレーライス → オムライス → えびピラフ → ピザトースト → ハンバーグ → プリン → クリームソーダ. Then: すてきな メニューに なりました！
- The asks teach the diet chunk before it's needed: 「サンドイッチに ハムが はいっています。」, then 「ハムは にくです。にくを たべない おきゃくさんも います。」 (learn にく), then 「にくが はいっていない サンドイッチも ほしいです。ツナサンドです！」
- **22 new words**, all both doors, all in Learn a new word (new sections **On the menu** and **Food**, open once メニュー is learned):
  - dishes: サンドイッチ ツナサンド ナポリタン カレーライス オムライス えびピラフ ピザトースト ハンバーグ プリン クリームソーダ
  - meat: にく ハム ベーコン ソーセージ ぶたにく とりにく ぎゅうにく (alt forms ポーク チキン ビーフ accepted)
  - what she eats: ごはん やさい チーズ えび ツナ (with existing パン たまご ぎゅうにゅう)
- **What's in it:** each dish lists its ingredients as chips with picture and kana; English only while that word is new; a dashed chip is a word still to learn, and tapping it teaches it. Ingredients were chosen to show real hidden meat: カレーライス has ぶたにく, オムライス hides とりにく in the rice, ピザトースト has ベーコン, ナポリタン has ソーセージ.
- **Meat links to the farm animal (Amelia):** ぶたにく, とりにく and ぎゅうにく carry a little flag with the animal's face, and "Inside this word" shows ぶた + にく, とり + にく, ぎゅう + にく, with the menu forms (とん〜, ポーク; チキン, からあげ; ぎゅう〜, ビーフ). The にく card lists every meat word she knows.
- Menu words live inside the cafe, like the cafe things: not placed in the village, not in rumors, parcels or "これ、なに？". When one wears, the status line opens its mend directly.
- Prices on the menu (¥450 to ¥1,000); serving a customer earns the dish's price.

### Customers who don't eat meat (diet strand)
- Unlocks once サンドイッチ, ハム, にく and ツナサンド are in. A customer sits at the table with a "?"; the cafe and the menu both get **A customer has a question**.
- The customer (a person or an animal that eats; never a tree, and never the pig, cow or birds whose meat is on the menu) points at a dish: 「これは にくが はいっていますか。」 She looks at the chips and answers 「はい、はいっています。」 or 「いいえ、はいっていません。」: tap one, or **Write it instead** (はい or いいえ is enough; the keyboard opens only then, so the dish stays on screen).
- Right, no meat: 「よかった！ これを ください。」 → Serve → 「いただきます！ … おいしい！ ありがとう！」 and the price is earned.
- Right, meat: 「そうですか。にくは たべません。じゃあ、〜を ください。」 and she serves a meat-free dish instead.
- **No failure:** saying いいえ to a meat dish gets 「あ、〜が はいっています！ にくは たべません… さかなは だいじょうぶです。」, the meat chip lights up, and the same customer asks about another dish, always a meat-free one, so the visit ends well. Saying はい to a meat-free dish gets 「え？ にくは はいっていませんよ。だいじょうぶです！ これを ください。」 and she serves it.
- The English line under the question shows for her first three right answers, then fades.
- Next step, not built yet: わたし orders for herself (にく なしで おねがいします; さかなは たべますが、にくは たべません).

### Lia's playtest notes
- **Overalls** now have a striped shirt with sleeves and a collar underneath (they read as no shirt).
- **The straw hat** read as a One Piece homage: it's now a floppy **sun hat** with a sky-blue ribbon, bow tails and a pink flower.
- **Bandanas:** a pink polka-dot bandana tied at the side, and a blue bandana headband.
- **Curly hair:** short curls redrawn from real curls, plus **long curls** and **curly puff** (11 hairstyles). This goes past Amelia's bounded look set (9 hairs, 2 hats) at Lia's request.
- **Ticket letters:** whoever writes about a ticket has lost theirs: 「たいへん！ きっぷを なくしました！」

### Questions for Myriad
1. **Wording:** 「ハムは にくです。」 uses は in a fixed X は Y です frame, before build 8's わたしは/これは. OK, or should the owner say 「ハムも にくです」 or something else?
2. The owner's menu lines use some untaught grammar (〜ない, 〜かな, デザート), with English below and tap-to-hear on every word. OK as exposure?
3. 「きっぷを なくしました」 brings in を and a past verb (なくしました) before build 9. The alternative is 「きっぷが ありません！」 (no new verb). Which do you prefer?
4. Should the English under 「これは にくが はいっていますか。」 fade after three right answers, or stay?
5. カレーライス is listed with ぶたにく (Kanto); Kansai curry is usually ぎゅうにく. Keep pork?
6. Should meat art have faces like every other food? It's consistent, but a smiling steak may feel odd. Your call.

## Round 5 (Dec 18, ~11:30 PM): two more of Lia's playtest notes

Sheets: **C18** (residents go to what they love; clip **build7-sheetC18-loves-clip.webm**) and **C19** (the ✓ holds longer).

- **The ✓ holds longer.** After she writes a new word correctly, the green ✓ correct now stays about 1.75 s before the word arrives (it was 0.75 s, and with Enter or OK it closed at once). Typing and the keyboard are locked during the hold.
- **Residents go to what they love (Lia).** Set down something a resident loves within reach (about a fifth of the village's width), or set the resident down near it, and the resident trots over to stand beside it, then says 「〜、だいすき！」. The bee flies over and hovers above. It counts as an encounter with the loved word. Pairs come from the five-hearts bible and the wish web:
  - うま → ほしくさ (Lia's example); はち → はな or はちのす (Lia's example; the nearer one)
  - うさぎ → にんじん; くま → はちみつ; うし → くさ; ねこ → こねこ; いぬ → こいぬ; ペンギン → こおり; あかちゃん → ぎゅうにゅう; おんなのこ → あめ (candy)
  - Left out on purpose: anything that would walk into the sky or the water (the penguin and snow, the frog and rain, the duck and water, the cat and fish).

### Questions for Myriad
7. One line for every pair, 「〜、だいすき！」, so it's predictable and reusable. Or should some get their own lines (the bee: 「はちのす！ おうちだ！」)?
8. Are any of the added pairs wrong for the village? For example, is a cat trotting to a kitten fine?
- **Who is asking 「これ、なに？」 (Lia: it wasn't clear who was asking, so she spent time searching).** When a resident asks, the view now pans gently to them. They get a pink arrow bouncing above the bubble (Lia's ask) and a soft glow at their feet. If she scrolls away, a small pill at the edge of the village shows the asker's face and 「これ、なに？」 with an arrow pointing the way; tapping it scrolls back to them. Sheet **C20**.

## Round 6: build 7.1 polish (Myriad's build 7 review, Dec 19)

Myriad's answers, and what changed. Sheets **C13v2** (meat without faces) and **C21** (the rest of the polish).

- **あお (new colour word).** A deeper blue (#4f7fc9) sits in Recolor right beside みずいろ, so the two can be compared. It's in Learn a new word's Colors section and gets a paint pot by the town street. Arrival line: "A pot of blue paint, deeper than みずいろ!" / 「あおい ペンキ！ みずいろより こい いろです。」. The みずいろ card's inside-word note now reads みず + いろ, "The color of water: light blue. あお is a deeper blue." The swatch grid is now 7 across, so 13 swatches sit in two rows.
- **くろ stays soft charcoal.** On a black or dark coat, the eyes get a thin pale ring so they don't disappear. Only the eyes change, not the fur.
- **メニュー label.** Once メニュー is learned: the game menu's title reads メニュー, the café button reads 「メニュー · N of 10」, and Back reads 「← メニュー」. Before that it stays in English.
- **Q3, the ticket letter** now reads 「たいへん！ きっぷが ありません！」: no new verb, and no を. Help! glosses it as "My ticket is gone!"
- **Q6: no faces on meat.** にく, ハム, ベーコン, ソーセージ, ぶたにく, とりにく and ぎゅうにく are drawn as plain cuts. The small animal flags on pork, chicken and beef stay, since those link the cut to the farm animal (Amelia's ruling). Everything she eats keeps its face.
- **US spellings in player-facing text:** "Choose what to practice", "Practicing", "whenever you want to practice letters", "move it, recolor it or change its size", "Want to practice kana letters?". Code comments weren't touched.
- **No change needed:** Q1 (「ハムは にくです」), Q2 (exposure grammar), Q4 (the English already fades after 3 right answers), Q5 (カレーライス with ぶたにく), Q7 (one 〜、だいすき！ line), Q8 (pairs), ARRIVE_JA, the coin purse lines, and the café ask order.
- **Noted for a later word list:** さいふ.

## Round 7: build 7.2, one aid at a time (Amelia, Dec 19)

Amelia's ruling: "on the first mistake, give the tip only. On the second mistake, then light up the next needed key on the keyboard. Not both at once." Sheet **C22**.

- `hintAfterMiss` now goes: 1st miss, the written tip only and no key lit. 2nd miss, the next needed key lights (if a wrong letter is still in the box, that key is delete; once cleared, the next letter lights). 3rd miss and on, the whole word in rainbow order, as before. This applies everywhere the keyboard hints run: lessons, mending, the shop, Go shopping, the café kana drill, letters, and これ、なに？.
- The written tips already step up the same way: the 1st points at the wrong part, the 2nd names the next letter ("It starts with と"), and the 3rd gives the whole word. So the lit key now arrives together with the tip that names it.
- One wording change, in the café kana drill: the 1st miss used to say "The glowing key is the next one…", but nothing glows yet now. It's now "Not quite. Listen again: か." The glowing-key line moves to the 2nd miss.
- Unchanged: the "Show me" buttons still light the whole word, since she asked for it. The guided first lesson still lights its keys, since that's teaching and not a miss.
- **On hold:** fading labels for fully learned words, until Amelia picks the trigger (the live 3-day rule or "fully learned").

## Round 7b: labels fade as words settle (Amelia, Dec 19)

Amelia's final ruling: "learned → 3-day grace → faded → tap to peek". Plus "Hide label" on a placed thing's menu. Sheet **C23**.

- "Fully learned" uses the game's existing known measure: 8 meetings across 3 different places (lessons, mending, letters, the shop and so on). It's the same measure the budget checker uses.
- A word's label shows while the word is new and still being learned. Once the word becomes known, the label stays 3 more days (on the village clock, so time away from a paused town doesn't count), then fades. Tapping the thing peeks the label for 6 seconds, as before. This replaces the Dec 18 rule (3 days from first learning).
- Words that were already known before this change start their 3 days the first time she sees them, so nothing disappears all at once on update day.
- **Hide label / Show label** sits on every placed thing's card beside Move it and Recolor, and on the mailbox card. It overrides the rule for that one thing: Hide label keeps a label off, and Show label keeps a faded label on. Pressing it again hands the thing back to the rule. Tap-to-peek still works on hidden labels.
- Worn things still show no label, as before, so a label never gives away a word she's being asked to remember.

## Fix 7.3: staying inside the café (Amelia's bug, Dec 19)

Bug: after テーブル arrived, she was suddenly outside the café. Reproduced on live 7.2. The lesson card sits at the top of the screen, and the café card that replaces it sits lower. So a tap just above the café card, where the lesson's picture had been, landed on the backdrop, which closes any card. A second, related leak: during the ✓ hold the keyboard was switched off by letting taps pass through it, so a tap there could also reach the backdrop.

- The café, its menu, the customers with a question, and the lessons for café words now close only with ✕. A tap beside the card does nothing there. Outdoor cards still close with a tap outside, as before.
- During the ✓ hold the keys still do nothing, but a tap on them no longer reaches the backdrop.
- No text or art changed, so there's no sheet.

## Round 8: build 7.4, the owner becomes her server (Amelia, Dec 19)

Amelia's design: "once the owner has the things he needs... he stops asking for furniture and becomes her server. He shows her the menu. The menu is a mini-game inside the cafe: four items with pictures... She taps the menu, taps an item's picture, and the learn-it screen opens for that word." Sheets **C24** (flow) and **C25** (art).

- Once all 9 furnishings are in, the owner stops asking. His line becomes 「いらっしゃいませ！ メニューです。」 ("Welcome! Here's the menu."), and the big button opens the menu. Tapping the menu on the wall opens it too.
- **The menu** shows every item as a picture. One she hasn't learned has a dashed edge, its English name and its price, plus "Tap the picture to learn it." Tapping opens the lesson right there in the café, and afterwards she's back on the menu with the new item highlighted, in kana, with its price and what's in it. The lessons for café words close only with ✕ (fix 7.3).
- **Order:** "Drinks and sweets" comes first, starting with her four (カフェラテ, ショートケーキ, パフェ, ミルクティー), then プリン and クリームソーダ. "Food" follows, with the 8 dishes already in the game.
- **New words** (home: menu): カフェラテ ¥500 (coffee and milk), ショートケーキ ¥550 (egg and milk), パフェ ¥850 (milk), ミルクティー ¥450 (milk). Arrival lines: "A cafe latte with a heart in the foam!" 「ハートの カフェラテ！」, "Strawberry shortcake, the classic Japanese cake!" 「いちごの ショートケーキ！」, "A tall parfait, layer on layer!" 「たかい パフェ！」, "A warm milk tea." 「あたたかい ミルクティー。」. Inside-words: カフェ + ラテ, ミルク + ティー (ミルク is another word for ぎゅうにゅう, which she knows).
- **にく** used to be one of the owner's asks. It now sits as a tap-to-learn chip at the top of the Food section ("All the meat here is にく"), once she knows a dish with meat in it. So the no-meat customers can still unlock.
- The owner's old one-at-a-time dish asks (MENU_ASK) are no longer used. Dishes and ingredients she has already learned stay learned.

### Questions for Myriad
9. Are the arrival lines all right? They use untaught いちご, たかい and あたたかい as exposure (your Q2 rule).
10. Ingredients: should parfait list more than milk? The game has no words yet for cream, fruit or cornflakes.
11. Section titles stay in English for now ("Drinks and sweets", "Food"). Should they become interface words later (のみもの, たべもの)?

### Round 9 (Dec 19): Look around gets tabs (Lia)

Lia: "The words you can learn list is getting really long ... let's put tabs at the top for the categories we already have."

- Look around now opens on a strip of tabs, one per existing category (Around the village, In the water, On the land, In the sky, Getting around, At the shop, In town, Colors, and the café ones once they open), each with a count of words still to learn. Only the chosen tab's pictures show.
- The strip stays pinned at the top while a long tab scrolls, and slides sideways when there are more tabs than fit.
- The game remembers the last tab used, so reopening Look around returns to it. A category with nothing left to learn drops out of the strip; if only one category remains, it shows as before, with no tabs.
- Write a word and every picture work as before (a picture opens its lesson).
- Sheet: C26. Question 12 for Myriad: the tab names are English. Should they become interface words later (e.g. Colors → いろ once いろ is known), like メニュー?

### Round 10 (Dec 19): the sky grows with the view (Amelia's playtest)

Amelia: zoomed all the way out, the top of the view is empty sky; the sun is as high as it can go and nothing can be placed up there.

- Measured: at the furthest zoom on a phone, about 45% of the view sat above the highest spot anything could go (sun, moon and clouds stopped at y 84), and a strip of grass below the lowest.
- Change: the sun, moon, stars, clouds, wind, snow, rain and rainbow now live in a sky that stretches with the view. Each keeps its place between the top of the screen and the horizon, so zoomed out they spread up into the sky, and she can move any of them anywhere up there; zoomed in, they sit exactly where they always did (checked: same pixel at the closest zoom).
- Framing: zoomed out, a little less empty grass shows under the village (20% of the extra height instead of 30%), and the rest is the now-usable sky.
- Saves are unchanged: a sky thing's saved height is still 84 to 260, read against the current view.
- Sheet: C27 (before on live 7.5, after, the sun moved into the middle sky, closest zoom unchanged).

### Round 11 (Dec 19): fixes from the five-tester playtest of 7.5 (Lia: "Yes please")

- Food and café words with no café: a letter or Write a word could teach とりにく or ミルクティー in a village with no café, and the empty café menu opened. Now the word is learned and waits: 「カフェが できるまで、まって います。」 ("It will wait for the café."). Mending one no longer opens the café either. (Myriad: please check the Japanese line.)
- Random letters never ask for café, menu or food words (35 words), so no meat requests and no dishes before the café's own order. Checked over 200 random letters: none.
- Start a new town asks first: "Town 2 starts empty, with no words yet. Town 1 and its 9 words stay safe and wait just as you left them. To go back, open the menu and tap Town 1." Buttons: Stay in Town 1 (big) and Start Town 2 (calm, not the red delete colour).
- Toasts never cover an open card: while a card is open, the toast sits inside it under the top row (Help! and ✕ stay clear), then folds away. If the card closes first, the rest of the toast shows over the village. The arrival bar hides while a card is open.
- Status line: worn things come first, and a waiting mystery parcel is mentioned beside them ("2 things are wearing down. Tap one to mend it. A mystery parcel waits by the mailbox too.").
- Hint ladder (Amelia's ruling, report bug 6): on the second miss the note no longer names the next kana; it says "Listen again, then try the glowing key." and only the key lights. With a phone keyboard, where no key can light, the written tip stays as the second aid.
- Sheet: C28.

### Round 12 (Dec 19): the rest of the five-tester report (Lia: "thoroughly review the testers reports and make any bug edits we need to")

Wording (mostly the Professor). Japanese lines for Myriad to check are marked ▸.
- Spacing: おんなのひと and おんなのこ are written as one word everywhere (they were split as おんなの ひと, おんなの こ in arrival lines).
- むら → まち in the two lines that still said village as むら (the mountain and わたし arrivals), to match まち everywhere else.
- ▸ Things that aren't alive no longer "get well" when mended: 「なおりました！」 (living things keep 「げんきに なりました！」).
- ▸ Moving a thing that isn't alive: 'In its new spot.' / 「ここに おきました。」 (living things keep "Settled in." / 「ここに おちつきました。」).
- ▸ Stone arrival: 「にわに いしが あります。」 (was いしが おちつきました).
- ▸ Café counter: 「マスターが ほしかった カウンターが できました！」 (was マスターの ほしかった ところに…).
- ▸ Counters in kana, never a digit before a counter (the Professor: 4にち reads wrong): letters ひとつ…とお and いっつう…じゅっつう; days away いちにち…とおか, so 「よっかぶりだね。」; more than ten says たくさん (「たくさんの ことば」).
- まん's English now says "said with a number: いちまん is 10,000", so it isn't read as 10,000 on its own.
- Same sound: あめ (rain) and あめ (candy) cards each note the other, with the Tokyo pitch (あ↘め rain, あめ↗ candy). はち (bee) and はち (8) note each other ("the picture tells you which one"). こい notes "deep", as in こい いろ. The note only shows once the other word exists.
- Typing: おんな is accepted for おんなのひと with a kind note ("おんな on its own sounds blunt. おんなのひと is the kind way to say it."); おんなのかた is accepted as the polite form.

Diet strand
- ▸ Only people ask about meat (おんなのひと, おんなのこ, のうか; otherwise an unnamed おきゃくさん). Animals asking "is there meat in it?" read as a joke.
- ▸ A wrong はい on a meat-free dish: the owner steps in, 「あ、にくは はいっていません。だいじょうぶですよ。」 ("Ah, there's no meat in it. It's fine."). Before, the customer corrected her, which made the customer know the dish better than the server.
- The はい / いいえ buttons now break after 、 and keep each phrase whole.

Screens
- Practice on a known word says "You know this one, so its English stays hidden." (testers thought the English was missing).
- Japanese text wraps between words, not mid-word (letters, lines, notes).
- The guide bubble no longer catches taps meant for things under it (only its ✕ does).
- Labels pushed up to avoid each other get a dotted stem down to their thing, and labels near the village edge stay inside it.
- A long town name plus the wallet squeezed the title to "Ja…"; when it can't fit, the title hides.
- Status line reminds her about a dropped coin purse: "Someone dropped a coin purse. Tap it, then move it beside the well to give it back."
- Welcome back's "Do you remember…?" row doesn't ask the same word twice.
- Wish web: the penguin's freezer wish needs ゆき as well as こおり (Newbie learned こおり first and got the freezer wish out of order).

Residents (the Storyteller's bug S1)
- A resident now goes to a thing they love when it arrives, wherever it lands, and says 〜、だいすき！ (before, only a thing moved by hand set it off). It works both ways: the carrot arriving near the rabbit, or the rabbit arriving where a carrot is. Moving by hand still works as before.
- While a resident talks, the labels step aside and the speaker comes to the front, so the bubble is never covered.

- Sheets: C29 (wording), C30 (screens), C31 (loves on arrival). Checks: preflight 25 of 25, 0 errors.
- Not bugs, written up as proposals for Lia, Amelia and Myriad (see the proposals doc): ordering as the customer, things to spend the wallet on, letters that feel random, pacing toward "known", tab names as interface words, holding wish words out of Look around. The ending has its own proposal.
