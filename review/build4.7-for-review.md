# Build 4.7: Amelia's Dec 18 queue, for review (Myriad reviews, Amelia decides)

Not live yet. It ships when these sheets are approved.

## Sheets
1. **build4.7-sheet1-labels.png**: floating word labels. A little speech-bubble tag holds the kana over each thing in the village and bobs gently. Its colour shows where the word lives: peach around the village, blue for water, green for land, yellow for sky.
2. **build4.7-sheet2-art-fixes.png**: the tree trunk now runs up into the canopy (no white gap), and the white chef's-hat shape is off the bread.
3. **build4.7-sheet3-motion.png** + **build4.7-sheet3-motion.webm**: the fish's bubbles rise and fade on a loop, like the rain. Fish in the pond swim back and forth and turn at each end. Farm animals on the farm side get small moves: the chicken pecks, the pig wiggles, the cow sways and the horse hops.
4. **build4.7-sheet4-typing-and-desktop.png**: auto-check, and the desktop size cap. See below.

## New player-facing text
- Auto-check: when the typed word is right, the note reads **✓ correct** (green), and the word moves in or is mended with no OK press. This is Amelia's own wording. OK stays for a wrong try or for help, which gets the same prompt-first correction as before.

## Readings taken, please confirm or correct
- **Labels on worn things:** the label is hidden while a thing is worn, because showing it would give away the word she is being asked to recall. It comes back once she mends it.
- **Labels everywhere at once:** every learned word shows its label, with no on/off setting. In a full village some labels overlap (for example ちょうちょう, はな and はち by the tree). An option is to show labels only for recent words, or only on tap.
- **"Right spot" for farm animals:** the horse, cow, pig and chicken count as being in the right spot anywhere on the farm and meadow side (left of the plot). Placed elsewhere, they stand still. Before this build the horse, pig and chicken wandered wherever they stood. The meadow animals (bear, fox, rabbit, etc.) are unchanged.
- **Fish:** こい and さかな swim only inside the pond. Placed outside it, they stand still. Before this build they drifted wherever they stood.
- **Auto-check on two-length words:** おんな is accepted for おんなのひと, and ちょうちょ for ちょうちょう. When the typed word is also the start of a longer accepted form, the check waits 1.4 seconds in case she is still typing.

## Not changed
- The kana counter's register still uses OK (it is a letter drill, not a word).
- Desktop: the card is capped at 480 px wide and the keyboard at 560 px, both centred. Phones look the same as before.
