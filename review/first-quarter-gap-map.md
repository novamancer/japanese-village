# First-quarter Japanese vs. the village: a gap map (not a build)

*For Myriad's review. Amelia makes the rulings. No game code changes with this file. Written 19 Dec 2026 from build 6 (branch `claude/project-thread-wr5njl`, head 066af58; main/live is version 5 at d5d8f03). It builds on `review/grammar-proposal.md` (branch `claude/project-thread-0ny9fe`, cited below as "the grammar proposal") and the research report `english-to-japanese-learning-research.md` ("the report").*

## The short version

**Not yet.** Measured against a real first-quarter course (Genki I lessons 1 to 4), the village today covers kana, a strong set of picture nouns, numbers and money, and a few shop phrases. It covers roughly **one word in sixteen** of the course's core vocabulary and **almost none of its grammar**, because the village has no verbs, no time, no self-introduction and no sentence the player builds herself beyond the shop line.

The good news is that almost every missing piece already has a natural home in the village: the clock and calendar the game already reads for mail timing, わたし from build 6, the cafe, the town street, the shop, and the placement system (うえ / した / なか are literally what dragging things around does). Section 5 maps the gaps into five builds (7 to 11) that would take the village to roughly first-quarter level, without breaking kana only, both doors, no failure, or accidentally immersive. Kanji is the one item that does break a rule, so it is a ruling for Amelia (section 6).

## 1. What "first quarter" means

Most US universities teach first-quarter Japanese from **Genki I (3rd ed.), lessons 1 to 4**; some reach into lesson 5. The University of Washington's first-quarter course is a typical example. Its stated goals, by the end of the quarter, are that students can:

| Course goal | Genki lesson |
|---|---|
| Talk with people they meet for the first time | L1 あたらしいともだち |
| Shop and eat out | L2 かいもの |
| Describe their daily schedule; extend, accept or decline invitations | L3 デートのやくそく |
| Describe locations, and things in the past | L4 はじめてのデート |

…plus **read and write all hiragana and katakana, and recognise and write about 30 kanji**, with chapter tests in listening and reading and an **oral assessment** in week 10. The 30 kanji are exactly Genki's lesson 3 and 4 sets.

Sources: [UW Japanese 101 syllabus](https://courses.washington.edu/jlang101/Japan101_A22/Japan101_syllabus.htm); [UW Japanese 111 schedule](https://courses.washington.edu/jlang101/Japan101_A21/Japan111_schedule.xls.pdf) (an intensive section, chapters 1 to 5 in one quarter); [MIT 21G.501 Japanese I](https://ocw.mit.edu/courses/global-languages/21g-501-japanese-i-fall-2019/syllabus/); kanji lists from [Kanshudo, Genki L4](https://www.kanshudo.com/collections/genki/1-4) and [UT Austin Genki L3 sheet](https://www.laits.utexas.edu/japanese/joshu/kanji/genki/vol1/practice/genki_kanji_L3.pdf); grammar outline cross-checked against [UW lecture notes, L4](https://courses.washington.edu/jlang101/Japan101_A22/101_lecture13.pdf). Vocabulary lists in section 3 follow Genki I 3rd edition; **Myriad, please verify them against the book**, since they were compiled from memory and public lesson notes, not the book itself.

## 2. What the village already covers

Counted from `WORDS` in index.html on the build 6 branch: 88 words (all nouns, numbers, places, ください, いくら, わたし).

| Area | Village has | First-quarter fit |
|---|---|---|
| Hiragana | All of it: typing, both doors, kana refresher, beat game for mora | **Covered**, and better practised than most courses |
| Katakana | Typing works (build 6 tested katakana input); words: パン, バス, ホテル, カプセルホテル, ペンギン, ポスト | **Partly.** The chart is in the refresher, but only six katakana words. L2 to L4 bring about 25 katakana loanwords (list in §3) |
| Numbers | 1 to 10, ひゃく, せん, まん, and generated compounds with the sound changes (さんびゃく, さんぜん, いっせんえん…) | **Mostly covered.** Missing: 0 (ゼロ / れい), and 11 to 99 as numbers in their own right outside prices; phone numbers, ages (〜さい), years in school (〜ねんせい) |
| Money and shopping | えん, いくら, おかね, みせ, ください, ひとつ〜みっつ, prices, real coins; いらっしゃいませ and ありがとうございました heard in the shop | **Covered for L2's shopping core.** Missing: これ / それ / あれ, この / その / あの, (〜を) おねがいします, たかい, じゃあ, どうぞ, どうも |
| Places | えき, バスてい, ぎんこう, ホテル, パンや, みせ, いえ | Overlaps L2 to L4: ぎんこう, バスてい, ホテル, いえ |
| Animals, nature, food | ~55 picture nouns | Only ねこ, いぬ, さかな, みず, パン are in Genki L1 to 4. The rest are good words the course simply doesn't teach yet |
| People | おんなのひと, おんなのこ, あかちゃん, わたし | Missing: ひと, おとこのひと, おとこのこ, こども, ともだち, せんせい, がくせい, あなた. **Note:** project notes speak of a "man" resident, but there is no おとこのひと word in WORDS; Myriad may want to check whether that was intended |
| Greetings | こんにちは, ありがとう, いつも ありがとう, いいえ appear in letters and bubbles | **Heard, never taught.** None are word cards |
| Grammar in use | パン ふたつ ください (shop), 〜が ほしいです, とても さむいです, あったかい！ (letters, toasts) | **Not taught**; see the grammar proposal §2. No verbs at all |
| Time, days, dates | None (the game reads the real clock for mail but never names it) | **Missing entirely** |
| Kanji | None, by rule | **Missing by design** (ruling needed, §6) |
| Speaking | Text-to-speech on every word; Practice offers an optional "say it aloud"; beat game | **Listening partly; speaking barely.** No back-and-forth exchange where she answers a question |

Rough coverage of Genki L1 to 4 core vocabulary (about 230 words, not counting greetings and numbers): **about 14 words, roughly 6%.** Numbers and money are the exception, at about 80%.

## 3. Exactly what is missing

Words the village already has are left out. Items marked ★ already appear somewhere in the game (letters, bubbles, shop) but aren't learnable words yet.

### Greetings and set phrases (Genki "Greetings", taught before L1)

おはよう / おはようございます, こんにちは★, こんばんは, さようなら, おやすみ / おやすみなさい, ありがとう★ / ありがとうございます★, すみません, いいえ★, いってきます / いってらっしゃい, ただいま / おかえり, いただきます, ごちそうさま, はじめまして, よろしく おねがいします. Also from L1 to L4 dialogues: はい, ええ, あのう, そうですか, そうですね, どうぞ, どうも, じゃあ, でも, ごめんなさい, もしもし.

### Lesson 1: meeting people

- **Vocabulary:** だいがく, こうこう, がくせい, だいがくせい, りゅうがくせい, せんせい, 〜ねんせい, せんこう, 〜さん, 〜じん (アメリカじん, にほんじん), 〜ご (にほんご, えいご), いま, ごぜん, ごご, 〜じ, はん, でんわ, ばんごう, なまえ, なん / なに, にほん, アメリカ, 〜さい, ゼロ / れい.
- **Grammar:** X は Y です (わたしは 〜です); questions with か (がくせいですか); noun の noun (わたしの なまえ, にほんごの せんせい); telling time (〜じ, 〜じはん); phone numbers; ages.

### Lesson 2: shopping

- **Vocabulary:** これ, それ, あれ, どれ, この, その, あの, どの, ここ, そこ, あそこ, どこ, だれ, おいしい, たかい, にく, とんかつ, やさい, メニュー, えんぴつ, かさ, かばん, くつ, さいふ, ジーンズ, じしょ, じてんしゃ, しんぶん, Tシャツ, とけい, ノート, ペン, ぼうし, ほん, きっさてん, トイレ, としょかん, ゆうびんきょく, (〜を) おねがいします, どうぞ, どうも, じゃあ.
- **Grammar:** これ / それ / あれ / どれ; この / その / あの / どの + noun; ここ / そこ / あそこ / どこ; だれの; も ("also": わたしも); じゃないです (noun negative); ね and よ.
- **Numbers:** hundreds to tens of thousands with sound changes (the village already has these through prices).

### Lesson 3: daily schedule and invitations

- **Verbs (15):** いく, かえる, きく, のむ, はなす, よむ, おきる, たべる, ねる, みる, くる, する, べんきょうする, plus ある / いる in L4. All in ます form: いきます, かえります, ききます, のみます, はなします, よみます, おきます, たべます, ねます, みます, きます, します, べんきょうします.
- **Nouns:** えいが, おんがく, ざっし, スポーツ, デート, テニス, テレビ, アイスクリーム, あさごはん, ひるごはん, ばんごはん, ハンバーガー, おさけ, おちゃ, コーヒー, うち, がっこう, あさ, あした, いつ, きょう, こんばん, しゅうまつ, どようび, にちようび, まいにち, まいばん.
- **Other:** いい, はやい, あまり, ぜんぜん, たいてい, ちょっと, ときどき, よく, そうですね, でも, どうですか.
- **Grammar:** ます / ません (present affirmative and negative); verb groups (る-verbs, う-verbs, irregular する / くる); particles を (object), で (place of action), に / へ (goal), に (time); time words without に (きょう, あした, まいにち); 〜ませんか (invitations) and how to accept or decline; frequency adverbs (よく, ときどき, ぜんぜん〜ません, あまり〜ません); basic word order (topic, time, place, object, verb).

### Lesson 4: locations and the past

- **Verbs:** あう, ある, かう, かく, とる, まつ, わかる, いる.
- **Nouns:** アルバイト, かいもの, クラス, あなた, いす, おみやげ, こども, ごはん, しゃしん, つくえ, てがみ, ひと, メール, おてら, こうえん, スーパー, デパート, びょういん, ほんや, まち, レストラン, きのう, せんしゅう, とき, げつようび, かようび, すいようび, もくようび, きんようび, 〜じかん.
- **Location words:** うえ, した, まえ, うしろ, みぎ, ひだり, なか, ちかく, となり, あいだ.
- **Other:** 〜ぐらい, だから, たくさん, 〜と (with / and), どうして, ひとりで.
- **Grammar:** X が あります (things) / います (living things); describing where things are (ねこは いすの したに います); past of です (でした, じゃなかったです); past of verbs (ました, ませんでした); も with other particles; 〜じかん (duration); たくさん; と ("with", "and").

### Katakana loanwords in L1 to L4 (for the katakana gap)

アメリカ, メニュー, ジーンズ, Tシャツ, ノート, ペン, トイレ, スポーツ, テニス, テレビ, デート, アイスクリーム, ハンバーガー, コーヒー, アルバイト, クラス, メール, スーパー, デパート, レストラン, ゼロ. (Village already has: パン, バス, ホテル.)

### Kanji (30, Genki L3 and L4)

一 二 三 四 五 六 七 八 九 十 百 千 万 円 時 · 日 本 人 月 火 水 木 金 土 曜 上 下 中 半.

### Skills, not words

- **Self-introduction**, spoken and written.
- **Answering questions**: hearing a question and producing an answer (なんじですか → 〜じです). The village has no question it asks her that she answers in a sentence.
- **Listening to short dialogues** and picking out the information.
- **Reading short passages** (a self-introduction, a diary entry, a letter). The village letters are the seed of this.
- **Speaking** in a short conversation (the oral assessment).

## 4. Rules the mapping keeps

| Rule | How the map keeps it |
|---|---|
| Kana only | Everything in builds 7 to 11 is kana. Kanji is held for Amelia's ruling (§6) and, if approved, is an opt-in layer that never replaces kana |
| Both doors always | Every new item is pickable (tiles, pictures) and typeable, including sentences, as the shop already does |
| Gloss / picture fades per word | New verbs get a scene picture; little words get the grammar proposal's "job picture" treatment; time words get the clock |
| No failure state | A "wrong" sentence makes the village do what she actually said (grammar proposal §3). Declining an invitation is a real, fine choice, not a miss |
| Accidentally immersive | Nothing is announced as "lesson 3". Words arrive through residents, letters, the clock, the cafe and the street, then a card offers itself |
| The report | Verbs come in scenes, not lists (Rule 6); 8 to 10 encounters across 3 contexts before "known" (Rule 4); she always speaks です / ます (Rule 11); recall beats recognition (Rule 5) |
| Grammar proposal | Its ladder is the backbone. This map adds the vocabulary and situations around it and fixes an order |

**One tension to settle.** Genki puts は on day one (わたしは 〜です), while the report and the grammar proposal hold は-vs-が until about 150 to 200 words. Proposed reconciliation: は enters in build 7 only inside two fixed frames, わたしは 〜です and これは 〜です, as a chunk with no contrast taught. The は / が contrast still waits for story scrolls. Myriad, please rule (open question 1).

## 5. Proposed mapping into builds

Each build is about one Genki lesson's worth of situations, plus the matching grammar proposal steps. Sizes are guesses. Build 6 (in review) is not touched. The feature order (encounter engine → dictogloss → second-reading) slots in as noted.

### Build 7: "Hello, I'm…" (greetings, self-introduction, little words) · Genki Greetings + L1

- **Little words** (grammar proposal Step 1): が, を, です, ほしい become learnable, counted where they already appear. Add は (in frames only), か, の, も.
- **Greetings as chunks, at the real time of day.** Residents greet her with おはよう in the morning, こんにちは by day, こんばんは in the evening and おやすみ at night, using the clock the game already reads. いただきます and ごちそうさま happen in the cafe. いってきます / ただいま when she leaves and comes back to the game. Each greeting becomes a card the first time she hears it.
- **わたし introduces herself** (build 6's わたし is the hook). The first time わたし meets a resident: はじめまして. わたしは ＿＿ です. よろしく おねがいします. Her name is typed in kana once. Residents then call her 〜さん.
- **Residents ask, she answers** (the first back-and-forth): おなまえは？, 〜ですか？ → はい / いいえ. Both doors.
- **People words**: ひと, おとこのひと, おとこのこ, こども, ともだち, せんせい, がくせい, あなた.
- **Numbers**: ゼロ, 11 to 99 as words; 〜さい (residents tell their ages, which is cute: the baby is ゼロさい).
- **Encounter engine** lands here: it is what spreads greetings and little words across three contexts (letters, bubbles, cafe).
- **Grammar covered:** X は Y です (frame), か questions, の (わたしの いえ, ねこの なまえ), も (わたしも！).

### Build 8: "What time is it?" (clock and calendar) · Genki L1 time + L3 time words

- **A clock (とけい) in the village**, a placeable word, that shows the real time. Tapping it: いま なんじですか → 〜じ / 〜じはん, with ごぜん / ごご. Residents ask her the time; she answers.
- **Day and night words** tied to the real sky: あさ, ばん, こんばん, まいにち, まいばん.
- **Days of the week**: the mail already arrives one letter per day while she is away. Each day's letter is dated in kana (きょうは もくようびです), so げつようび to にちようび are met naturally, seven contexts a week. きょう, あした, きのう, しゅうまつ, せんしゅう.
- **Daily-life nouns** for the schedule: あさごはん, ひるごはん, ばんごはん, がっこう, だいがく, うち.
- **Grammar covered:** telling time, time nouns with and without に (prepared for verbs in build 9).

### Build 9: "The village does what you say" (first verbs) · Genki L3, part 1

- **Tell the village** (grammar proposal Step 3), starting with およぎます as proposed, then the L3 verbs in their scenes:
  - たべます / のみます: the cafe, where customers eat and drink. New menu words: おちゃ, コーヒー, ごはん, にく, やさい, とんかつ, アイスクリーム, ハンバーガー, メニュー. (Amelia's request for customers is the natural place; the ¥ shop already exists for paying.)
  - ねます / おきます: residents sleep at night and wake in the morning, using build 8's clock.
  - みます: テレビ and えいが (a little cinema or a TV in a house).
  - よみます: ほん, ざっし, しんぶん, and てがみ, since her letters are exactly this.
  - ききます: おんがく (the beat game's music can be what residents listen to).
  - はなします, します, べんきょうします: residents talking in pairs; にほんごを べんきょうします is her own line.
- **ません**: she can say a resident doesn't do something, and they stop (ねこは ねません → the cat stays awake). This is also the first real choice the request system can use.
- **を with two nouns** (grammar proposal Step 4): うさぎが にんじんを たべます, from the pairing bible, with silly swaps performed literally.
- **Grammar covered:** ます / ません, verb groups (implicitly: she meets る-verbs and う-verbs; no tables), を.

### Build 10: "Out on the town" (places, things, pointing, going) · Genki L2 + L3, part 2

- **More street buildings** on build 6's scrolling map: きっさてん (the cafe finally gets its own word), こうえん, としょかん, ゆうびんきょく (where ポスト letters go), スーパー, デパート, レストラン, ほんや, びょういん, がっこう, だいがく, おてら, トイレ. まち for the whole street.
- **Going places:** いきます / きます / かえります with に / へ, and で for what happens there (としょかんで ほんを よみます). Residents walk where she sends them. This is the grammar proposal's "later" に / で step, now that the map exists.
- **Pointing words by distance**, which zoom and scroll make physical: これ / それ / あれ, ここ / そこ / あそこ, どれ / どこ. In the shop: これを ください, あれは いくらですか.
- **Things to buy and wear**: shop goods (ほん, ペン, ノート, えんぴつ, かさ, かばん, さいふ, とけい, じしょ, じてんしゃ, しんぶん), and わたし's look creator gets worded clothes (ぼうし, くつ, Tシャツ, ジーンズ). だれの かさですか with residents' belongings.
- **Shop phrases**: 〜を おねがいします, たかい, おいしい, じゃあ, どうぞ, どうも; noun negative じゃないです (これは ねこじゃないです).
- **Invitations** (〜ませんか): residents invite her (いっしょに えいがを みませんか). She can accept (いいですね！) or decline (ちょっと…). Both are fine; each sets a small storyline going, which suits "accidentally immersive".
- **Frequency adverbs** through the cafe hearts: a resident with many hearts is one who よく きます; a rare visitor ときどき.

### Build 11: "Where is it? What happened?" (location and the past) · Genki L4

- **あります / います**: the village already splits things that move (residents, who can visit the cafe) from things that don't. That is exactly the あります / います line, so it can be shown, not explained.
- **Placing by sentence** (a small north-star moment): she says ねこは いすの うえに います and the cat hops onto the chair. Location words: うえ, した, まえ, うしろ, みぎ, ひだり, なか, ちかく, となり, あいだ. Furniture: いす, つくえ.
- **The past, through the village's memory.** When she returns, residents' letters and bubbles tell what happened while she was away, in the past: きのう、うさぎが にんじんを たべました. Encouragement lines (already ruled to check real village state) move into the past too: きのう パンを かいましたね！ This also starts the "residents notice changes" social web.
- **でした / じゃなかったです**, ました / ませんでした.
- **New verbs**: あいます, かいます, かきます (she writes a letter back: grammar proposal Step 5), とります (しゃしん: a photo mode of her village), まちます (at the バスてい), わかります.
- **Other**: と (いぬと ねこ, ともだちと), 〜じかん, たくさん, 〜ぐらい, おみやげ, かいもの, アルバイト.

### Running alongside every build

- **Dictogloss** (next in the feature order after the encounter engine) is the natural listening and grammar check for builds 9 to 11: she hears a three-line village story and rebuilds it from tiles.
- **Story scrolls** at ≥98% known words become possible around build 9, when there are enough verbs for a story. They carry は vs が later, as the report says.
- **Second reading** fits build 11's past-tense letters.
- **Speaking** stays optional and gentle: every sentence she builds is spoken back; the "say it aloud" invite extends from words to sentences. Voice input (Japanese speech recognition) is a possible later door for the oral side, but browser support varies, so it's an idea, not a proposal.

### Pace, roughly

Builds 7 to 11 add about 260 words and phrases to the current 88. At the report's bar (8 to 10 encounters across 3 contexts), and if she meets 3 to 5 new words a day, that is around two to three months of play, which is close to a real quarter. This is a guess, not a measurement.

## 6. Kanji: a ruling for Amelia

A first quarter expects about 30 kanji. The village rule is kana only. Every one of the 30 already has a village home in this map:

| Kanji | Where it would live |
|---|---|
| 一 二 三 四 五 六 七 八 九 十 百 千 万 円 | Price tags in the shop and the ¥ coins (already built) |
| 時 半 | The clock (build 8) |
| 日 月 火 水 木 金 土 曜 | The date on each day's letter (build 8) |
| 上 下 中 | Placing by sentence (build 11) |
| 日 本 人 | にほんじん in self-introductions (build 7) |

**Options:** (a) keep kana only for now and revisit after build 11 (recommended, since kana and grammar are the bigger gaps and the report puts literacy load first); (b) add an opt-in "signs" layer from build 8 that shows these kanji above the kana on tags, the clock and letters, recognition only, never required; (c) keep kana only permanently.

## 7. Open questions for Myriad

1. **は on day one:** allow は only inside the frames わたしは 〜です and これは 〜です in build 7, with the contrast still held for stories? (§4)
2. **Vocabulary lists:** please verify §3 against Genki I 3rd ed. Should the target follow Genki exactly, or swap Genki's student-life words (せんこう, りゅうがくせい, 〜ねんせい, アルバイト, クラス) for village equivalents, since Amelia is learning for a honeymoon trip, not a university?
3. **Build order:** is greetings → clock → verbs → town → past the right order, or should verbs (build 9) come straight after build 7 because they are the north-star moment?
4. **Clock:** real device time, or a village clock she can set? Real time ties to mail and greetings; a settable one lets her practise any hour.
5. **Verb groups:** no conjugation tables, as the grammar proposal says. Is meeting only ます / ません / ました / ませんでした enough for this stage, with dictionary form left for later? (Genki itself waits until L6 to L8 for te-form and plain form.)
6. **おとこのひと:** notes mention a "man" resident, but WORDS has no おとこのひと. Intended gap or an oversight?
7. **Coverage check:** should budget.html gain a "Genki L1 to 4" target list, so the gap can be measured as builds land?

## 8. Rulings for Amelia (after Myriad's review)

- Approve the direction: take the village to first-quarter level over builds 7 to 11?
- Kanji: option (a), (b) or (c) from §6.
- Which build should come first after build 6?
- Student-life words: keep Genki's, or swap for trip words (open question 2)?
