# Review: 008s-john-law-short (reviewer, 2026-12-05)

## Verdict: FIX (2 visual items must change; facts all pass)

## Facts: all PASS (each checked against 2+ sources)
| Claim | Verdict | Sources |
|---|---|---|
| 1694, John Law killed a man (Edward "Beau" Wilson) in a duel in London (Bloomsbury Square) | PASS | Wikipedia "John Law (economist)"; The Scotsman, "The Edinburgh gambler and murderer who bankrupted France"; Britannica also confirms the duel and the killing |
| Sentenced to death for murder | PASS | Wikipedia ("found guilty of murder and sentenced to death"); Historic New Orleans Collection, "The Rise and Fall of John Law" ("Sentenced to death for killing a man in a duel"); Scotsman ("convicted of murder at Old Bailey"). Note: the sentence was later commuted to a fine (manslaughter). Leaving that out of a 30 s Short is fine; the claim as spoken is true. |
| Escaped prison and fled abroad | PASS | HNOC (escaped King's Bench prison); Scotsman (escaped, rowed down the Thames to a ship for Amsterdam); Wikipedia (escaped to Amsterdam) |
| In Paris he sold paper money and Mississippi Company shares | PASS | Britannica (founded a bank in Paris that issued notes); Wikipedia (Banque Générale, later Banque Royale; Mississippi/Indies Company); MDAH Mississippi History Now |
| In one year a share went from about 500 livres to 10,000 | PASS | MDAH ("started at around 500 livres" Jan 1719; "By December 1719 ... 10,000 livres"); Scotsman ("from the initial 500 livres to 10,000 livres during 1719"); HNOC (peak "over 10,000 livres"). Good call to cut the 18,000 figure. |
| By 1720 he ran France's finances | PASS | Wikipedia (Controller-General of Finances, 5 January 1720); MDAH (January 1720); HNOC |
| Then it all crashed (1720) | PASS | MDAH (fall from Jan 1720, 1,000 livres by Dec 1720); Wikipedia; Britannica (forced to flee France in 1720) |
| Died poor in Venice | PASS | Britannica ("died March 21, 1729, Venice ... He died in Venice a poor man"); Wikipedia ("died poor in 1729"); Scotsman ("died a poor man in Venice in 1729") |
| Hook/title: "Sentenced to death, then he ran France's money" | PASS | Combination of the above |
| "One man printed the money and sold the shares" | PASS (fair simplification) | He ran the note-issuing Banque Royale and the Company of the Indies at the same time (Wikipedia, MDAH) |

## Visuals
- Captions: readable on every frame, white with dark outline, nothing overlapping. PASS.
- Hook text fits in 3 lines at the top; "FRANCE'S MONEY" sits on the forehead/eyes of the portrait but stays readable. OK.
- Portrait (Casimir Balthazar, John Law) is the right person, period art. PASS.
- 4.3-6 s Bloomsbury Square print (1787): right place, later date; acceptable.
- 6-8.8 s Schenk print "Jean Law ... Controleur General des Finances en 1720": right person but shows him as minister in 1720 while the voice says the 1694 duel. Acceptable (optional: swap the order so the Bloomsbury print covers the whole duel line).
- 11-15 s Banque Royale note 1720 and Rue Quincampoix 1720 engraving: excellent match.
- 20-23 s Dutch 1720 Bubble satire ("De malle actionisten...") and Venice (Canaletto-style San Simeone Piccolo): good match.
- 27-31 s portrait then hourglass on rocks by the sea: OK (timeless close-up).

## FIX list
1. **What:** Replace the Pixabay "candle dark" clip (s2_1.mp4) in scene 3 ("He escaped prison and fled abroad", 8.9-11.2 s).
   **Where:** `scenes[2].shots` = `s2_1.mp4@1`.
   **Why:** It shows an open Bible-style book (page heading "Of the Sixth Petition in the Lord's Prayer") with a hand turning the page: no link to a prison escape, and a religious text is off-topic. The Newgate prison engraving `s2_0.jpg` is already downloaded (look at it first; if it is fine, use `s2_0.jpg#pan=in`). Note Law escaped from King's Bench prison, not Newgate (HNOC), so a generic prison engraving or a ship/Thames/Amsterdam period view is safest; do not caption it as a named prison.
2. **What:** Replace the same book clip in scene 5 ("...to ten thousand", about 17.5-20 s).
   **Where:** `scenes[4].shots` second item `s2_1.mp4@4`.
   **Why:** The big number lands on a Lord's Prayer page and a hand; the money climax needs a money visual. Use the already-fetched `s4_0.jpg` (Het groote tafereel der dwaasheid, 1720) or `s4_1.mp4` (gold coins) after checking them.
3. **Optional (packaging):** The title has no search keyword ("John Law" / "Mississippi Bubble"). It is 46 chars, true and a strong paradox hook, so keep it if you prefer; otherwise e.g. "John Law: Sentenced to Death, Then Ran France" (45 chars). Either way put "John Law" and "Mississippi Bubble" in the first description line.

## Packaging
- Title "Sentenced to Death, Then He Ran France's Money": 46 chars (<= 50), true. Keyword not early (see item 3).
- Cover: portrait + 4 lines, gold "FRANCE'S MONEY"; reads clearly at small preview size. PASS.
- Hook in first sentence and on screen from frame 0. PASS.
- Length 31.6 s (within 25-35 s). PASS.

Re-render needed after items 1-2 (visual only, voice unchanged).


## Fixes applied (main run)
1. Scene 3 now uses the Newgate-gate engraving s2_0 (no prison named on screen); candle/book clip removed.
2. Scene 5 now uses Rue Quincampoix 1720 + the Dutch 1720 satire s5_0; book clip removed.
3. Title changed to "John Law: Sentenced to Death, Then Ran France" (keyword first). Re-rendered 31.4 s.
