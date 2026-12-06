# Review: 009s-mansa-musa-short (independent reviewer, 2026-12-07)

## Verdict: FIX (1 required item, 1 optional)

### Required
1. **Thumbnail (thumb_1.jpg / thumb.jpg): the text block covers Mansa Musa's face and crown completely.**
   At 320x180 (and in the 1080x1920 version) the viewer sees only "HE MADE GOLD CHEAP" over a robe and throne;
   the face, the strongest subject per channel/thumbnail_playbook.md, is hidden. Fix: move the 3 text lines to the
   lower third (over the robe/throne), or shift the image down so the crowned head shows above the text, then rerun
   `python3 engine/thumbnail.py 009s-mansa-musa-short 1`. Text itself is bold, high-contrast and readable at small size.

### Optional (wording, not a factual error)
2. Hook/say "stayed down for twelve years" (0:00-0:05) and title "for 12 Years": al-Umari writes "This has been the state
   of affairs for about twelve years until this day", i.e. still depressed about 12 years later, when he was writing
   (he did not say it then recovered). "Stayed down for twelve years" is a fair short form; if you want to be strict,
   say "about twelve years". World History Encyclopedia ("12 years for the gold market to recover") and BU African
   Studies ("stayed low for about twelve years") support the current wording. I do not require a change.

## Fact check (each 2+ sources)
- Mansa Musa of Mali reached Cairo in 1324 on the way to Mecca: OK. UH Digital History intro (1324); World History
  Encyclopedia (July 1324, en route to Mecca); Britannica Musa I of Mali.
- Gold to the Sultan's treasury and officials: OK. al-Umari via World History Commons and UH Digital History:
  "forwarded to the royal treasury many loads of unworked native gold" / "left no court emir nor holder of a royal
  office without the gift of a load of gold." "Showered" is fair.
- Mithqal never below 25 dirhams before, 22 or less after: OK. Same two al-Umari copies: "did not go below 25 dirhams
  and was generally above" / "does not exceed 22 dirhams or less." Narration's "a measure of gold" and "silver
  dirhams" are accurate glosses.
- About twelve years: OK (see item 2). al-Umari (WHC, UH); WHE; BU African Studies.
- Ran short of money and borrowed from Cairo merchants: OK. Strayer, Ways of the World (Macmillan): "had to borrow
  money from Egyptian merchants at high interest rates"; World History Encyclopedia: "left the city in debt";
  Wikipedia (al-Umari / Ibn Khaldun) as listed in facts_checked (I could not fetch Wikipedia directly, the page was
  blocked; two other sources suffice). Placement "on the way home" matches the standard account (he borrowed in
  Cairo on the return leg).
- Title "Mansa Musa Made Gold Cheap for 12 Years" and thumb "HE MADE GOLD CHEAP": true in substance (gold's value
  in Egypt fell vs silver for ~12 years per al-Umari). OK.

## Frames (check_*.jpg + my own extraction every 2 s and 1 fps at 22-30 s)
- Captions readable everywhere (white serif with dark outline); no overlaps. Hook text at 0:00-0:05 sits over the
  crown, readable.
- Art matches narration: Catalan Atlas Mansa Musa (0-5 s, 29-32 s), camel silhouette (Mali reached Cairo), Roberts
  Cairo street/bazaar (Cairo, Sultan's gifts), Mamluk dinar/dirham (gold vs silver dirhams), Roberts Cairo citadel
  with caravan (way home / Cairo merchants). Good.
- Pixabay candle/book clip (about 23.5-27 s): pages show only blurred lines of print; no word is legible even at full
  1080x1920 crop; nothing modern or religious visible. OK.
- No modern people, gore or wrong person. Brief cross-fade ghost caption at ~27 s is normal transition.

## Packaging
- Title 39 chars, keyword "Mansa Musa" first, number + claim against expectation, true. OK.
- Hook in the first sentence (spoken) and on screen. OK.
- Length 32.1 s (target 25-35). OK.
- Thumbnail: readable but hides the face (item 1).

Sources: https://worldhistorycommons.org/al-umaris-account-mansa-musas-visit-cairo ;
https://www.digitalhistory.uh.edu/active_learning/explorations/1492/mansa_musa_visit.cfm ;
https://www.worldhistory.org/Mansa_Musa_I/ ; https://www.bu.edu/africa/outreach/teachingresources/history/k_o_mali/ ;
https://digfir-published.macmillanusa.com/strayer3e/strayer3e_ch9_20.html ; https://www.britannica.com/biography/Musa-I-of-Mali


## Fix applied (main run)
1. Thumbnail redone: portrait moved down under a dark blurred band so the crowned face shows below the text (r_musa_thumb.jpg). Optional item 2 kept as is (reviewer: fair short form of "about twelve years").
