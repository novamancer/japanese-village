# Grammar in the village — a proposal (not a build)

*Lia approved the suggested first step (§6) on Dec 18, 7:24 PM PT; it is built for review, see `grammar-step1-for-review.md`.*

*For Myriad's review. Amelia makes the rulings. No game code changes with this file. Written 19 Dec 2026 from main at 4480c74 and the research report `english-to-japanese-learning-research.md` (cited below as "the report", §section / Rule n).*

## The short version

Grammar is not missing from the village by accident, and nothing is broken. The report says that for an English speaker, the way grammar should enter at this stage is **inside whole sentences she uses, not as rules** (Rule 7, Rule 2). That is already starting: the shop line パン ふたつ ください and the letters' 〜が ほしいです are grammar arriving in frames. Lia's own read (19 Dec) matches: most of it will come through letters, requests and stories, with "some gentle intentional" on top.

What is missing is the *intentional* part. Right now the little words (が, を, です, ほしい) are never taught, never counted as known, and the village never reacts to them. This proposal makes them learnable like any other word, and then lets the village **act out her sentences**, so that particles are something she sees *do* things rather than something she memorises. That is a small, cute first version of the north star (language makes the world move).

## 1. What the report says about grammar for an English speaker

- **Where the difficulty really is.** For English speakers the time goes into literacy and particles/politeness, "in that order" (§1, net profile). Verb-last order and particles after the noun mean "English speakers can decode word-by-word and still miss who did what until the verb arrives" (§1 table, SOV row).
- **Particles change meaning.** Learner particle errors are frequent and meaning-changing: を → が flips who is acted on (§1, particles row).
- **は vs が is the trap.** It is discourse-level, a challenge even for advanced learners, and rule-first teaching ("wa = subject") actively misleads (§1). Rule 7: introduce the contrast only after ~150–200 words, through stories. The village has about 80 words now, so は-vs-が is **not** for now.
- **Particles early, implicitly, in fixed frames she completes** (Rule 7), each new particle getting production slots, not just exposure.
- **Sound-first, in a sentence, the day a word is met** (Rule 2). No isolated lists.
- **Recall beats recognition.** Picking from options is a ramp, not a residence (Rule 5, §4). Building a sentence herself is the stronger kind of practice.
- **Comprehension-first activities help early; production wins on delayed tests** (Shintani et al., §2). Processing Instruction (making the learner work out meaning from the particle) drove the early comprehension advantage. Explicit instruction adds durable gains too (Norris & Ortega, §2), so a little gentle explaining is supported, as long as it is short and comes after she has met the thing in use.
- **Politeness: she is always safe in です/ます** (Rule 11). Set phrases (ありがとう, いただきます) stay as chunks. No keigo production.
- **Thematic, not semantic sets** (Rule 6): verbs should come with the scenes they happen in, not as a list of verbs.
- **8–10 meaningful encounters across 3 contexts** before something counts as known (Rule 4). Grammar words should follow the same rule as nouns.

The report does **not** cover: recasts (a character repeating her line back correctly) as a correction method, the best order for introducing particles, or plain-vs-ます form for what a learner *produces* first. Those are flagged in the open questions.

## 2. What the game already does (checked in index.html on main)

| Where | What she sees | Grammar in it | Taught? |
|---|---|---|---|
| Shop (v5) | パン ふたつ ください, built from tiles or typed | Thing + count + request. を is dropped; パンを ふたつ ください is accepted as an alternative but never shown | ください is a word card; を is not |
| Letters | こんにちは！ / とても さむいです。 / たいようが ほしいです。 | が, ほしい, です, とても, さむい | No. Only the wanted thing and the sender count as encounters |
| Heart letters | いつも ありがとう！ だいすき！ 〜が ほしいです。 | same, plus いつも, だいすき | No |
| Thank-you toast | あったかい！ ありがとう！ | adjective as exclamation | No |
| Budget checker (v5) | marks particles as new | Rule from build 5: "Particles and grammar bits count as words. The game doesn't teach them yet, so they always show as new" | — |

The last row is the honest problem: by the game's own budget checker, every letter fails the 98%-known rule forever, because が / です / ほしい can never become known. Teaching them fixes that as well.

## 3. How grammar can enter, inside the game's rules

| Game rule | How grammar keeps it |
|---|---|
| Kana only | Grammar words are kana tiles like any other: が, を, です. Sentences are written the way Japanese picture books are, with a space after each particle chunk: ねこが さかなを たべます (the letters already do this) |
| Both doors always | **Pick:** a tile row (the shop already has one). **Write:** type the whole line; spaces optional, as in the shop |
| Gloss/picture fades per word | Each grammar word gets a card with a tiny "job picture" (see §4) and a short English hint that fades exactly as nouns do |
| No failure state | A "wrong" sentence is still a sentence: the village performs what she actually said. Nothing is marked wrong |
| Corrections in character | A resident reacts to what happened (えっ？ さかなが？) and the needed tile glows, using the same ladder as the keyboard hints: first light the next needed tile, then if really stuck light the whole sentence in rainbow order |
| Village performs her sentences | The heart of it. Learned verbs become things residents can *do* when she says so |
| Accidentally immersive | Grammar is never announced as "grammar". It shows up in a bubble, a letter, a request, and then a card is offered: "Want to learn this little word?" |

## 4. The proposed ladder

Each step is small and could ship alone. Steps 3 onward wait on the encounter engine, which is already next in the feature order.

**Step 1 — Little words become real words.** が, を, です and ほしい (then とても, さむい, あつい) get word cards on a separate shelf called something like *little words* (name for Amelia). The card shows:
- the kana, its sound, and a fading English hint ("を — marks the thing that gets the action");
- a job picture instead of an object picture, e.g. for を an arrow from the cat to the fish; for が a little spotlight on who is doing it; for ほしい a heart-shaped wish bubble;
- an example line from her own village, using only words she knows.

They are met first where they already live (letters, shop) and counted as encounters there, so the budget checker can finally call them known.

**Step 2 — The shop says を out loud.** The shop line becomes パンを ふたつ ください as the line shown and spoken, with を as its own tile. Typing without を still counts as right, since Japanese speakers often drop it; the clerk just answers back with the full line (パンを ふたつですね). Gentle, intentional, and it reuses screens that are already approved.

**Step 3 — Tell the village (first verbs).** A new door on a resident's word card, next to Practice: *Tell* (name for Amelia). She builds 〜が 〜ます and the resident does it:
- およぎます (swim): koi, fish, duck, turtle, penguin; most already swim in the pond;
- とびます (fly): bird, butterfly, bee; already have ambient motion;
- ねます (sleep): cat, dog, baby; needs a small sleep pose.

Verbs are learned in the scene they belong to (Rule 6): およぎます is offered when she taps a swimming fish, not from a list. Verbs spawn nothing; they give existing residents a new thing they can do. That matches the north star: words make the world move.

**Step 4 — Who does what to whom (を with two nouns).** Built from the pairing list, which is already the bible: うさぎが にんじんを たべます, うしが くさを たべます, ねこが さかなを たべます.
- Swap the particles and the village does the silly thing: さかなが ねこを たべます gets a startled cat and a fish trying its best. No failure, a laugh, and the exact lesson the report says matters most (the particle, not the position, says who acts).
- Swap the *order* but keep the particles (さかなを ねこが たべます) and the village does the same normal thing, perhaps with a resident noting it is a fancy way to say it. That shows particles carry the roles.
- The comprehension version (hear a line, watch two possible scenes, tap the one it means) is the processing-instruction ramp. It comes before building, per Shintani, and never replaces building, per Rule 5.

**Step 5 — Letters she answers in sentences.** A letter asks たまごが ほしいです. She can already answer by learning the word. Later she can also reply with a sentence (たまごを どうぞ / はい、どうぞ), from tiles or typed. This is the accountability beat Rule 9 asks for after reading.

**Later, not now:** に and で with places (ねこが いえに いきます) once Build 6's map gives places to go; と (いぬと ねこ); の (ねこの いえ); ません (the negative) for the request system's real choices; は, and the は/が contrast through story scrolls after ~150–200 words (Rule 7). Dictogloss, already in the feature order, is a natural grammar activity: she hears a tiny story and rebuilds it from tiles, particles included.

## 5. What this proposal avoids on purpose

- No grammar tables, conjugation drills or rule screens.
- No は-vs-が explanation before the story scrolls can carry it.
- No plain/keigo choice for her to make. She speaks です/ます; residents may speak more politely to her, as listening only (Rule 11).
- No particle quiz that is only multiple choice. Every grammar item also gets build-it-yourself slots.
- No red marks, lost hearts or "wrong" sounds.

## 6. Suggested first step

**Step 1 plus a tiny Step 3, together:** make が, を, です and ほしい learnable little words (counted where they already appear), and add *Tell the village* with one verb, およぎます, since swimming animation already exists. That is one new card type, one new verb, and no new art except job pictures for four little words. It makes the letters honest under the budget checker, and it gives Amelia the first moment of a sentence making something happen.

If that feels right, a build would go through the usual review sheets in review/ (card shelf, one job picture per sheet, a webm of a fish swimming because she said so).

## 7. Open questions for Myriad

1. **Form of verbs she produces:** ます form (およぎます) or dictionary form (およぐ)? This proposal assumes ます, per Rule 11's "always safe in です/ます" and textbook practice. The report does not test this directly.
2. **Should を be required in the shop?** Proposed: shown and spoken, not required, with the clerk recasting. Is that consistent with the "no failure" and "recall direction" rules together?
3. **Recasts** (a resident repeating her line back correctly) are not covered by the report. Does Myriad want research on recasts vs prompts for adult beginners before Step 2's clerk line is approved?
4. **Silly sentences:** is a fish "eating" a cat cute enough for the village's tone? If not, the swap could instead produce a confused-but-harmless scene (the fish offering the carrot to the rabbit, etc.).
5. **Spacing convention:** particle attached to its noun with a space after (ねこが さかなを たべます), matching the letters, picture books and the shop. Confirm.
6. **Job pictures:** are pictures for particles honest, or does a picture for が over-teach a single meaning that later misleads (as the report warns "wa = subject" does)? Option: show the job only inside the example scene, never alone.
7. **Known threshold for little words:** same rule as nouns (~8 encounters, 3 contexts)? Particles will hit 8 very fast, but 3 *contexts* still means something.
8. **Order of particles after を and が:** no evidence in the report. Proposed: が, を (now), then に/で (with Build 6 places), と, の, も, then は via stories. Myriad's research call.
9. **Where it lives:** a *Tell* button on resident word cards, or a separate sentence-building corner like the cafe games? Proposed: on the card, so it stays inside the village.

## 8. Rulings for Amelia (after Myriad's review)

- Approve the direction (grammar as little words + the village performs her sentences)?
- The first verb: およぎます, or another she would rather see first?
- Names: the *little words* shelf and the *Tell* button.
- Silly swaps: yes, or keep every scene sensible?
