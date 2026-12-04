# Review: 004-mansa-musa ("Mansa Musa: So Rich He Made Gold Cheap", 9:00)

Reviewer: independent agent, 2026-12-05

## VERDICT: FIX

Six items below. Items 1-3 are visual. Items 4-6 change the narration, so the voice has to be re-rendered.

### FIX list

1. **Museum colour calibration strip on the David Roberts bazaar print.** Scene 19, about 231.6-254.6 s (clearly visible at 248 s, right edge of the print). The shot is `s19_0.jpg` (LOC "Bazaar of the silk mercers"). It is a scanner/museum artefact and looks unprofessional. Fix: crop off the right ~15% of s19_0.jpg, or replace it with another Roberts Cairo print (s0_1 or s23_1 are clean). Thumb option 3 has the same strip, but option 1 is the one chosen, so the thumbnail is fine.

2. **Modern person, and possibly a vehicle, in the Pixabay desert clip `s1_1.mp4`** (id-284566, "namibia drone"). A modern hiker in a T-shirt and shorts walks on the dune ridge in every sampled frame, with a dark object (likely a vehicle) in the dunes behind. This breaks the "never modern people" rule. It is used in scene 1 (~26 s), scene 11 (~143 s), scene 14 (~176 s), scene 20 (~256 s, "something strange happened to the price of gold"), scene 26 (~310 s) and scene 33 (~420 s). Fix: replace every `s1_1.mp4@…` shot with a people-free desert clip (new `find`, e.g. "sand dunes wind ripples" or "sand blowing dune crest", then check the sheet). Other options: `s11_0.mp4` camel silhouettes, or period art (`s36_0`, `s10_1`, `s37_1`). Scene 20 talks about the price of gold, so the dinar `s21_0` or a Catalan Atlas detail fits it better than any desert.

3. **Ocean-sunset clip `s0_2.mp4` is used where the narration is about gold.** The Pixabay item fetched for "gold nugget" is id-233867, sunset waves on the sea. It shows sea water at:
   - cold open ~6-12 s: "he gives away so much gold that gold itself gets cheaper" (the most important line of the video);
   - scene 8 ~101-106 s: "one of the richest kingdoms";
   - scene 19 ~238-254 s: "sent many loads of gold to the royal treasury", "flooded Cairo";
   - scene 23, second shot;
   - scene 32 ~395-410 s: "four hundred billion dollars".

   The art does not match the words. Fix: use gold imagery that fits the period instead: the Mamluk gold dinar `s21_0.jpg`, Catalan Atlas close-ups (`s7_0`, `s0_0`), or a new Pixabay "gold coins close up" or "gold dust" clip, checked for modern text. Avoid `s19_1` (bitcoin), and avoid `s23_0` and `s32_0` (modern bars stamped with readable "FINE GOLD" text).

4. **"He returned with scholars from Egypt."** Scene 29, ~329 s. I found no source that says the scholars came from Egypt. Britannica says al-Sahili was a poet and architect from Granada who travelled with Musa from Mecca. NatGeo Education says the scholars and architects came "from the Middle East… across the Islamic world". EBSCO Research Starters says "religious scholars… architects… from the Middle East". World History Encyclopedia says the architect came from Granada by way of Cairo. Fix: say "He returned with scholars and books, and he built." (or "scholars from across the Islamic world").

5. **"Parts of it still stand today, about seven hundred years later."** Scene 30, ~340 s. I could not confirm that any 14th-century fabric survives. Wikipedia (Djinguereber Mosque) records a renovation from 1570 under Qadi al-Aqib, a 2006 restoration that replaced ~50% of the beams, and later changes. The University of Michigan Khamseen page says "continually renovated and restored until today". Google Arts & Culture says al-Aqib added the southern section. The sources only support "the mosque still stands". Fix: "The mosque still stands today, rebuilt and restored many times over nearly seven hundred years." "Mud brick and wood" is fine: Wikipedia says earth plus organic materials such as straw and wood, and Google Arts & Culture says mudbrick.

6. **"So he sent two hundred ships west."** Scene 4, ~47 s. In al-Umari's account (Wikipedia "Atlantic voyage of the predecessor of Mansa Musa", from the Levtzion & Hopkins translation) there were 200 ships of men plus 200 more with gold, water and supplies. The second fleet was 2,000 ships: 1,000 for men and 1,000 for supplies. As written, the first number understates the source and does not match the way "two thousand" is counted. Fix: "So he sent two hundred ships full of men, and two hundred more with supplies, west into the Atlantic…" (or simply "hundreds of ships").

### Optional, not blocking
- "In July, thirteen twenty-four" (scene 17). Wikipedia (citing the Arabic chronicles: outskirts in July, entered the city on 19 July) is the only source I could confirm for the month. "About three months" is confirmed by Wikipedia (19 July to 18 October) and TheCollector. It is low risk. If you want strict 2-source compliance, say "In the summer of thirteen twenty-four" (matching the cold open).
- The Mamluk dinar shown (`s21_0`, an-Nasir Faraj, c.1400) is about 75 years later than Musa's visit. It is fine as a generic "Mamluk gold coin" but should not be described as a coin from Musa's time anywhere.

## Fact check (in say / stat / hook / title / thumbnail)

| Claim | Status | Sources |
|---|---|---|
| Cairo 1324; stayed ~3 months | OK | Wikipedia "Mansa Musa"; TheCollector; Britannica (1324) |
| July arrival | 1 source (see optional) | Wikipedia |
| Gold value fell in Cairo | OK | al-Umari via World History Commons; UH Digital History; BU African Studies (al-Maqrizi); Britannica |
| Mithqal never below 25 dirhams, after it 22 or less; ~12 years (stats too) | OK | World History Commons (al-Umari text); UH Digital History; Wikipedia; History.com and NatGeo (12 years) |
| "Twelve years later, a historian wrote its price still had not recovered" | OK ("this has been the state of affairs for about twelve years until this day") | WHC; UH |
| Refused to kiss the ground; bowed to God who created him | OK | WHC; UH Digital History |
| "came for the pilgrimage and nothing else" | OK | BU African Studies; Wikipedia |
| Gold to the treasury, emirs and officials; "incalculable profits"; "flooded Cairo with his benefactions" | OK (verbatim) | WHC; UH Digital History (same al-Umari translation) |
| Predecessor's voyage, one ship back, "river in the sea", 2,000 ships, Musa deputy, never seen again, single source | OK except the 200 count (FIX 6) | Wikipedia (Atlantic voyage); Wikipedia (Mansa Musa); Big Think |
| Some historians think Musa invented it to explain taking power | OK | Wikipedia "Mansa Musa" ("may have deposed his predecessor and devised the story"); Big Think |
| Ruled from around 1312 | OK | Wikipedia (most accepted); Britannica (1307 or 1312); NatGeo; WHE |
| Sundiata founder a few generations earlier | OK | Britannica (grandson or grandnephew); WHE; Wikipedia |
| Bambuk gold fields | OK | Wikipedia; WHE Mali Empire |
| Taghaza salt carried south for gold dust | OK | Wikipedia; WHE Mali Empire (salt from the north; gold dust as currency) |
| Taxed trade, tribute, bought goods to resell | OK | WHE Mali Empire (all three); Wikipedia (trade + tribute) |
| Caravan "tens of thousands"; "one estimate 60,000"; numbers rhetorical | OK | NatGeo, History.com (tens of thousands); Britannica (60,000); Wikipedia (rhetorical) |
| Borrowed from merchants, left Egypt in debt | OK | Wikipedia (debt to merchants such as Siraj al-Din); WHE Mansa Musa I ("left the city in debt") |
| Scholars from Egypt | FIX 4 | see above |
| Djinguereber mud brick and wood; parts still stand ~700 yrs | FIX 5 on "parts" | see above |
| Timbuktu centre of trade and learning | OK | WHE; NatGeo; Britannica |
| Catalan Atlas c.1375, Majorca, crown, gold, caption "richest and noblest ruler… abundance of gold"; British Library "earliest surviving map to depict Mansa Musa" | OK (BL wording exact) | British Library blog "African kings on medieval and renaissance maps"; Wikipedia Catalan Atlas; WHE |
| "$400 billion" online; no honest way to calculate | OK | Ancient Origins fact check (figure unverified; BBC and Money quotes: "impossible to pin down"); History.com ("nearly impossible to quantify") |
| "Imagine as much gold as you think a human being could possess and double it" (one historian) | OK (Rudolph Ware) | History.com; Ancient Origins/Money quotes of Ware; widely cited BBC/Time |
| Mali in decline within about a century; succession fights, trade routes, Songhai | OK | WHE Mali Empire (succession civil wars, shifting routes, Tuareg 1433, Songhai c.1468); EBSCO (slow decline after Sulayman) |
| John Law, Mississippi Bubble, 1720 Paris fortunes then ruin | OK (standard history; Britannica "Mississippi Bubble" 1719-20) | general reference |
| Title / thumbnail: gold got cheaper because of Musa | OK as al-Umari's claim; script correctly adds "Historians cannot be sure" | WHC; Wikipedia (Schultz caveat) |

## Frames (about 75 moments sampled plus all check_*.jpg)
- Captions are readable everywhere, including light backgrounds (Catalan Atlas, Askia tomb at ~416 s, checked at full resolution). The cards (Chapters One-Five) fit; "What the Gold Teaches" wraps cleanly onto 2 lines. The stats "22 DIRHAMS" and "12 YEARS" are readable.
- Art matches the words except for items 1-3. Nothing gory, no wrong person. The Catalan Atlas Musa is used correctly.
- Minor: the quill/candle clip `s3_1` has a pocket watch and a ring on the hand. It is a timeless prop and acceptable.
- `s15_0` (LOC caravan) and `s27_1` (Cologne Cathedral inscription) are in stock but not used. Keep it that way.

## Packaging
- Title "Mansa Musa: So Rich He Made Gold Cheap": 39 chars, keyword in the first 2 words, a named person plus a claim against expectation, and true to the video. PASS.
- Thumbnail option 1 "TOO MUCH / GOLD" with the Catalan Musa: reads well at 320x180, one gold word, a strong single subject. PASS.
- Cold open: starts inside the Cairo moment, the first visual is the Catalan Musa (same as the thumbnail), and the hook is in the first lines. PASS. Its second shot (~6 s, Roberts Cairo street) is fine, but the third shot (sea waves, ~9-12 s) must change (FIX 3).

## Notes for learnings.md
- Pixabay results for "gold nugget" came back as sunset sea water, and "sand dunes desert" came back with a modern hiker. Always open the actual clip frames, not just the tags, before reusing a clip across many scenes.
- LOC scans of David Roberts prints often include a colour calibration strip. Crop before use.

## Blocked during review
- https://www.worldhistory.org/Mansa_Musa_I/ (permission timeout; the .md version was read instead)
- https://globalcapitalism.site.ox.ac.uk/.../ghoc_mansa_musa_in_mali.pdf (permission timeout)


## Fixes applied (main run)
All 6 items fixed: Roberts bazaar print cropped (s19_0c), every s1_1 (hiker) and s0_2 (sea, not gold) use replaced with camels/dinar/Catalan Atlas/maps; "scholars from Egypt" -> "scholars"; mosque "still stands, rebuilt and restored many times"; fleet "200 ships full of men, and 200 more with supplies"; "July" -> "summer". Re-rendered 9:02.
