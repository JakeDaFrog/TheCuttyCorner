# thecuttycorner.com: fix list

Audit of the live site on 2026-12-09. Put this file in the root of the site repo and ask Claude:
"Work through SITE-FIXES.md. Show me each change before saving it, and don't change wording beyond what's listed."

Notes for Claude:
- Static HTML site. Articles are `Articles/Article-N.html`; top-level pages are `index.html`, `articles.html`, `trips.html`, `videos.html`, `frogbags.html`.
- Fix only what is listed here. Don't rewrite the author's voice: casual phrasing like "send," "stoked," "hit the hay" is intentional.
- Check each item off as you go.

---

## 1. Broken things (do first)

- [x] **Broken Google Sheet link** in `Articles/Article-1.html` (Max's Nishiki parts list). The current URL `https://docs.google.com/spreadsheets/d/16Cic0Nogl1u8RA93fDjf3QqlZfUhaE8L6L7H9eWju0/edit?usp=sharing` returns 404 because the ID is one character short. **Jake must supply a fresh share link.** Ask him for it; don't guess. — *Resolved 2026-12-14: Jake didn't want to track one down, so the sentence referencing the spreadsheet was removed instead. See Section 5.*
- [x] **Homepage background 404.** `background-rotate.js` lists `/images/Home-15.jpg`, but the file on the server is `images/Home-15.JPG`. Rename the file to lowercase `.jpg` (preferred) or change the script to `.JPG`. Check the other `Home-*.jpg` names for the same case problem. — *Fixed 2026-12-14: confirmed still 404ing live (verified via curl against thecuttycorner.com, not just local `ls` — macOS's case-insensitive filesystem hid the mismatch from a local listing). Git was still tracking it as `Home-15.JPG`; re-staged as a proper rename to `Home-15.jpg` via a two-step `git mv`. All other `Home-*.jpg` names checked clean in `git ls-tree`. Staged, not yet committed/pushed.*
- [x] **Missing text** in `Article-1.html`: "you can reference either my master gear list. Both of these may offer you…" The second item is gone. Ask Jake what it was (probably a link to the Packing Lists article, `Article-6.html`, and/or the 2024 bike check, `Article-5.html`). — *Fixed 2026-12-14: "master gear list" now links to the Google Sheet, added "or my packing lists write-up" linking to `Article-6.html`.*

## 2. Trip Log dates (`trips.html`)

- [x] Big Sur Weekend `09-30-2025 - 09-31-2025`: September 31 doesn't exist. Ask Jake for the correct end date (probably 10-01-2025). — *Fixed 2026-12-14: confirmed 10-01-2025.*
- [x] Baja California Botanizing `01-19-2025 - 01-24-2026` → `01-19-2026 - 01-24-2026`
- [x] Carrizo Plains Overnighter `01-31-2025 - 02-01-2026` → `01-31-2026 - 02-01-2026`, and rename to "Carrizo Plain Overnighter"
- [x] Western Sierras Fishing Trip `07-01-2024 - 07-04-2024` sits between June and July 2021 entries. Probably `2021`. **Confirm with Jake.** — *Fixed 2026-12-14: confirmed 2021.*
- [x] The second "Field Quarter Trip 2" (Sierra Nevada Naturalizing, 05-28-2026) → "Field Quarter Trip 3"? **Confirm.** — *Fixed 2026-12-14: confirmed.*
- [x] "January Sendathon Week 3: Santa Cruz" → "January Sendathon ’24 Week 3: Santa Cruz"
- [x] The ’24 Sendathon entries use ‘ (left quote); change to ’ to match ’25
- [x] "Golden trout Wilderness Flyfishing" → "Golden Trout Wilderness Flyfishing"
- [x] Type column: "Bikepack" → "Bikepacking"; "Cabin time" → "Cabin Time"
- [x] The page says trips with articles are hyperlinked. Add links:
  - Tour De Los Padres 2024 → `Articles/Article-5.html`
  - Tour De Los Padres 2025 → `Articles/Article-8.html`
  - Arroyo Seco River Activities (08-08-2025) → `Articles/Article-10.html`
  - Santa Barbara Canyon Overnighter (12-19-2025) → `Articles/Article-12.html` (Winter Hot Springs)

## 3. Typos and grammar

### Article-1.html: Getting Started With Bikepacking — ALL FIXED 2026-12-14
- [x] "Throughout my time exploiting the outdoors" → "exploring"
- [x] "When I this particular bicycle fell into my hands, It looked" → "When this particular bicycle fell into my hands, it looked"
- [x] "a mile back form a friend" → "from"
- [x] "I also brough my crocs" → "brought my Crocs"
- [x] "I think a could match this setup" → "I think I could match this setup"
- [x] "basically means is does away with" → "basically means it does away with"
- [x] "adjusting brakes and you’re shifting" → "your shifting"
- [x] "Even if you’re eating is just a bite" → "your eating"
- [x] "the continuous steam of food" → "stream"
- [x] "a complicated fork in the trial" → "trail"
- [x] "you can zoom an and double check" → "zoom in and double-check"
- [x] "definitely something in there I had my sleeping quilt" → "definitely something in there. I had my sleeping quilt"
- [x] "The last piece of planning puzzle" → "of the planning puzzle"
- [x] "for your first trip, recommend this highly" → "I recommend this highly"
- [x] "pick up or print map for your route" → "print a map"
- [x] "cycling in it of itself" → "in and of itself"
- [x] "acting as your bikes rolling support" → "bike’s"
- [x] "This system has worked well for almost 200 years": pneumatic tubes date to the late 1880s → "for well over a century"
- [x] "tube and tire set up" → "setup"
- [x] "all in effort to make" → "all in an effort to make"
- [x] "1980’s 26er" → "1980s 26er"
- [x] "for my friends and I in the backcountry" → "me"
- [x] "I, along with some friends have had" → "I, along with some friends, have had"
- [x] "trip through in the Los Padres" → "trip through the Los Padres"
- [x] "even if they are nothing of interest for riding" → "even if there is nothing of interest"
- [x] "Food and Route Planning" in the five-section list → "Food, and Route Planning"
- [x] "essentially serve the same purpose; a bike" → colon
- [x] "in the La Panza’s" → "La Panzas"; "rockhopper" → "Rockhopper" (2×); "size 22 (A rare find" → "(a rare find"
- [x] "a ridiculous amount of them" → "number"
- [x] "the time of Purchase" → "purchase"; "Trail Mix" → "Trail mix"; "¼ cup Dehydrated" → "dehydrated"
- [x] Brand names: "Microshift advent" → "Microshift Advent"; "voile straps" → "Voile straps"; "Therma rest z-lite" → "Therm-a-Rest Z Lite"; "nemo tensor insulated" → "Nemo Tensor Insulated"; "google maps" → "Google Maps"

### Article-11.html: Arroyo Seco Overnighter January 2026 — ALL FIXED 2026-12-14
- [x] "a massive buck" → "a massive bull" (male elk are bulls)
- [x] "Coast Horned Lizard (Phrynosoma coronatum)" → "(Phrynosoma blainvillii)": current name for California populations
- [x] "San Joaquin Kitfox" → "San Joaquin kit fox"
- [x] "with Rainfall reaching" → "rainfall"
- [x] "After visiting our target area, the previous year" → remove the comma
- [x] "hackey sacked" → "hacky sacked"
- [x] "7~ hours" → "~7 hours"; "17~ miles" → "~17 miles"; "8k~ feet" → "~8k feet"
- [x] "1420 ft^3/s" → "1,420 cfs" (or "1,420 ft³/s")
- [x] "the most epic Elk sighting" → "elk"

### Article-13.html: Tour de Los Padres 2026
- [x] Aunt is "Julia" on Day 1 and "Julie" at the finish. **Ask Jake which is right.** — *Fixed 2026-12-14: confirmed "Julia"; fixed the finish-line mention.*
- [x] "Monte Arrido" → "Monte Arido"
- [x] "on route" → "en route" (2×)
- [x] "The day started with Rhys and I waking up" → "Rhys and me"
- [x] "Noble Romans" → "Noble Roman's"
- [x] "Lions Trail" vs "Lion Canyon": use one name. **Confirm with Jake.** — *Confirmed 2026-12-14: these are two distinct, sequential real places, not a naming inconsistency. Left as-is.*
- [x] "taking a 30-minute nap midway to check on Rhys" reads oddly. Flag for Jake rather than rewriting. — *Confirmed 2026-12-14: leave as-is, no change.*
- [x] "nearly inaccessible and having a body" → "nearly inaccessible, and having a body"

### Article-14.html: Golden Trout Wilderness Flyfishing — ALL FIXED 2026-12-14
- [x] "A gentle descent along some of the lower was unreal" → a word is missing. **Ask Jake** (probably "lower creek"). — *Fixed 2026-12-14: confirmed "lower creek".*
- [x] "We arrived to the Horseshoe Meadow lot" / "We arrived to a saddle" → "arrived at" (2×)
- [x] "on route" → "en route" (2×, plus a 3rd instance the audit missed)
- [x] "pastor and pollo" → "al pastor and pollo"
- [x] "little kern golden" → "Little Kern golden" (every instance, 3 total)
- [x] "California's state fish; the Golden Trout" → "California's state fish: the golden trout"
- [x] "one of my favorite sections for the route" → "of the route"
- [x] "a decent 6 inch golden trout" → "6-inch"
- [x] "A Castilleja lined, trout filled pool" → "A Castilleja-lined, trout-filled pool"
- [x] "MLK way" → "MLK Way" (or the real street name)

### Article-12.html: Winter Hot Springs Bikepacking — ALL FIXED 2026-12-14
- [x] "After finishing the decent" → "descent"
- [x] "we stopped to hit a classic stop at" → "we stopped at a classic spot,"
- [x] The "fraudulent permit" line is public. Ask Jake whether he wants to keep it. — *Confirmed 2026-12-14: keep as-is.*

### Article-10.html: Arroyo Seco River Activities — ALL FIXED 2026-12-14
- [x] "We Loaded up the car" → "loaded"
- [x] "hit the head early" → "hit the hay early"

### Article-3.html: 7.5oz Apex Open-Bottom Quilt — ALL FIXED 2026-12-14
- [x] "open-box, California winter quilt" → probably "open-bottom". **Confirm.** — *Fixed 2026-12-14: confirmed "open-bottom" (noted the article separately already uses "open-back" for a different feature, so ruled that out).*
- [x] "bivvy" → "bivy" (match the rest of the site)

### Article-4.html: Ultralight Pocket Bivy — ALL FIXED 2026-12-14
- [x] "the Borah bivys" → "bivies"
- [x] "where the dew points or rain calls for" → "call for"
- [x] "After some chilly and dewy Winter trips" → "winter"

### Article-5.html: TDLP 2024 Bike Check — ALL FIXED 2026-12-14
- [x] "30k of elevation" → "30k feet of climbing"
- [x] "SQlabs" → "SQlab"

### Article-7.html: January Sendathon ’25 Week 1 — ALL FIXED 2026-12-14
- [x] "The morning and ride back the next morning were" → "The ride back the next morning was"
- [x] "Beginners Bikepacking Guide" → "Beginner's Bikepacking Guide"
- [x] "in the middle of Winter" → "winter"

### Article-2.html: Half Dome — ALL FIXED 2026-12-14
- [x] "I got a call from my good friend Carson, he was following up" → "Carson. He was following up"
- [x] "we were in the first 7 people" → "among the first 7 people"

### videos.html — ALL FIXED 2026-12-14
- [x] "Drew and I going over our bikepacking rigs" → "Drew and me"
- [x] "Some videos filmed on a digicam, and other videos were shot on Hi8" → "Some videos were filmed on a digicam, and others were shot on Hi8"
- [x] The TDLP 2026 video has a title but no description, and the others have descriptions but no titles. Ask Jake which style he wants, and make them match. — *Confirmed 2026-12-14: leave as-is, no change.*

### index.html — FIXED 2026-12-14
- [x] "I hope you enjoy." → "I hope you enjoy it."

### articles.html
- [x] "Tour de Los Padres" vs "Tour De Los Padres": pick one capitalization site-wide (the event uses "Tour de Los Padres") — *Fixed 2026-12-14: applied to articles.html, trips.html (2 entries), Article-5.html title/header, Article-8.html title/header, and two mentions in Article-1.html (confirmed expanding scope beyond just articles.html with Jake).*

## 4. Performance and housekeeping (lower priority; confirm before doing)

- [x] **Resize images.** The images measured add up to about 83 MB, and many are 4–6.5 MB camera originals (`P1200740.JPG`, `Article-12-5.JPG`, `Home-18/19/20.jpg`, `Article-11-11.JPG`, `P1200231.JPG`, `Article-1-1.jpg`…). Resize to a max of 2000 px on the long edge at ~80% JPEG quality, and keep the originals out of the repo or in a separate folder. Ask Jake before overwriting originals. — *Fixed 2026-12-14: the actual scope was much bigger than this estimate — 302 of 330 images (not a handful) exceeded 2000px, totaling ~1.8GB, not ~83MB. Confirmed with Jake before proceeding. Resized all 302 to max 2000px/80% JPEG quality via `sips`; total images/ footprint dropped to ~291MB. Untouched originals preserved in `image-originals-backup/` (added to `.gitignore`, not pushed to the remote). Verified zero files remain over 2000px and spot-checked output quality.*
- [x] Add `loading="lazy"` to article images below the first one. — *Fixed 2026-12-14: applied to all 14 existing articles (Article-1 through Article-14; the new, uncommitted Article-15 draft was left untouched). Treated each page's top site-banner logo as "the first image" (always eager, it's above the fold on every page) and lazy-loaded every image after it, including each article's own hero/featured photo.*
- [x] `index.html` static markup features `Article-11`; `featured-articles.js` swaps it to Article 14 at runtime. Update the static HTML so search engines and link previews show the current post. — *Fixed 2026-12-14: updated the static featured-article block (link, image, tagline) to match `featuredArticles[0]` (Golden Trout Wilderness Flyfishing / Article-14.html).*
- [x] `weather-widget.js` loads on the homepage, but no weather element exists. Remove the script tag or add the widget back. **Ask Jake.** — *Fixed 2026-12-14: removed the script tag from index.html.*
- [x] Add a `<meta name="description">` to each page and a real `<h1>` heading (the article title) to each article. — *Fixed 2026-12-14. h1: converted the title `<p>` inside `.articles-description` to `<h1>` on all 13 existing articles (Article-15 draft excluded), with a CSS reset (`font: inherit; margin: 0;`) so it renders identically to before. Meta descriptions: added a one-sentence `<meta name="description">` to all 6 main pages (index, articles, trips, videos, frogbags, about) and all 13 articles, written from each page's actual content.*
- [x] Add `robots.txt` and `sitemap.xml`. — *Fixed 2026-12-14: added both at the repo root. Sitemap lists the 5 main pages and all 13 existing articles. Deliberately excluded `about.html` (not linked from anywhere in the site's navigation, and its asset paths look broken — see note below) and the in-progress `Article-15.html` draft.*
- [x] Embedded Google Sheets on Article-3, -4 and -6 use `/edit?usp=sharing` (shows the full editor with a "Sign in" button). Switch to `/preview`, as Article-8 does. — *Fixed 2026-12-14: switched all 3 to `/preview`, and added `title`/`loading="lazy"` to match Article-8's existing pattern.*
- [x] Third-party counter script `https://efreecode.com/js.js` plus the eXTReMe Tracker badge: consider removing. **Ask Jake.** — *Confirmed 2026-12-14: keep it.*

---

## 5. New findings from this pass (2026-12-14)

- **`about.html` appeared orphaned and broken.** Nothing on the site linked to it, and its asset paths (`../images/...`, `../style.css`) pointed one level up as if it lived in a subdirectory — but it sat at the repo root. — *Resolved 2026-12-14: Jake confirmed it should be archived, not fixed in place. Moved to `archive/about.html` via `git mv` (preserves history). Its relative paths already assumed a one-level-deep location, so no path edits were needed — they now resolve correctly. `images/About-Me-1.jpg` was left in place since it's also used on `index.html`.*
- **Broken Google Sheets link in `Article-1.html`** (Max's Nishiki parts list) — *Resolved 2026-12-14: Jake didn't want to track down a replacement link, so the whole sentence referencing the spreadsheet was removed instead.*
- The oddly-worded "30-minute nap" line in `Article-13.html` — *Confirmed 2026-12-14: Jake reviewed it and chose to leave it as-is.*
