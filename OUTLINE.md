# Design 8 · Maison Travertine: research + outline (v1)

**Pitch:** the invitation reads like a wedding put on by a private luxury hotel, not a party hall. The guest opens the link and sees one thing: a slab of warm travertine stone with the couple's monogram cut deep into it, and *their own family name* engraved underneath ("Reserved for the Shah family"). They press and hold. Light fills the engraving, and the camera pushes *through* the hollow of the letter into a full-screen photograph of the venue at dusk. After that, the weekend is a short stack of heavy cotton cards, one per event, that the guest flicks away one by one, like a concierge laying out a printed itinerary.

**The feeling we're selling:** quiet money. Big type, a lot of empty space, real materials (stone, cotton paper, linen), photography that looks like a hotel campaign. Nothing sparkles, nothing spins, nothing plays music. A $100,000 wedding doesn't shout.

**Who it's for:** modern, design-aware couples planning a destination or "weekend" wedding who would find marigolds and gold frames too loud. None of the seven earlier templates covers them.

Status: **approved and built 17 Dec 2026** (`index.html`, `invitation-single.html`, `image-prompts.md`) with the recommended answers: press-and-hold opener, Meher & Vihaan in Alibaug, personal-name links (`?for=`), English + Hindi only.

**Revised 17 Dec 2026 at your request:** tap to enter instead of press-and-hold; the first screen now has a deep-ink label with the full names, a large date, the venue and a rotating top line ("The wedding of" / "Reserved for the Shah family" / "Two days by the sea"); the cards are now a normal scrolling page where each card sticks and the next one slides over it (finger, mouse wheel, trackpad and the ‹ › buttons all work); bigger dates on every event card; a pressed frame line inside each card; the travel card's contacts fit; and new cards for the families (Chi. names, parents, grandparents, native place), blessings (ashirwad, mosal / maternal families, inviters), a welcome card (swagat list and a tahuko from the children), and a "Before the wedding" photo gallery with six photos and a full-screen viewer. Eleven cards in all.

---

## 0. No-match check against designs 1–7

I went through the code of all seven earlier designs (`index.html`, `invitation-2-film` … `invitation-7-curtain-garden`). Everything in the left column was used before, so design 8 **does not use it**.

| Used before (design) | What design 8 does instead |
|---|---|
| Openers: silk envelope + wax seal (1), developing the print (2), carved door (3), book cover (4), temple bell + Mushak + scroll (5), movie poster (6), voile curtains (7) | **Press-and-hold a travertine slab; zoom through the monogram.** Nothing opens, slides apart or unrolls. The hollow of the engraved letter becomes a window, and the camera flies through it into the photo (a mask-zoom, the technique luxury brand sites use) |
| Long vertical scroll (1, 2, 3, 6, 7), page turns (4), two-roller scroll (5) | **A stack of cotton cards you flick away** (one card per event). The page itself never scrolls. A small "02 / 06" counter sits in the corner, and you can flick a card back |
| Gold foil (1, 2), brass (3), silver ink (4), flat pigment (5), bronze ink (6), watercolour (7) | **No metallic and no paint.** The richness comes from material photography: stone grain, cotton fibre, linen weave. Text is "letterpress": pressed into the paper with a soft inner shadow, in one ink colour |
| Wax seal (1), bookplate (4), mauli knot (5), certificate seal (6), tassel cord + pressed flower (7) | **Blind-embossed monogram** (no ink, just a raised shape catching light) on the last card |
| Mandala/kolam (1), Sanjhi lace (4), manuscript painting (5), cinema type (6), botanical watercolour (7) | **No ornament at all.** The decoration is typography and proportion: oversized numerals, hairline rules, an off-centre grid |
| Arched plaque (1), cusped arch (3), stepwell gate (4), painted panels (5), poster frame (6), wash shapes (7) | **Straight-edged cards with a deckled cotton edge.** No arches, no frames, no borders |
| Motifs: marigold, toran, diya, kalash, mandap, petals (1–3); kites, parrot, elephant (4); Mushak, modak, bell (5); fountain, florals, butterfly (7) | **No illustrated motifs.** The only "objects" are in photographs: travertine, a single white tuberose stem, folded linen, the sea, a modern villa |
| Falling petals (1), water shimmer + butterfly (7) | Nothing moves in the background. The only motion is the cards and one slow light sweep across the stone |
| Film frames (2), photo gallery (3), venue photos (1–3), couple photo on endpaper (4) | **Full-bleed editorial photographs, one per card**, shot like a hotel campaign (architectural, calm, no faces). Not film-styled, no grain-and-light-leak look |
| Music/audio (1, 2, 3), bell strike (5) | **Silent.** No audio button |
| Countdown (2, 3), parallax (1, 3) | Neither |
| RSVP (2, 3), add to calendar (1–3), dress-code swatches (4), "ask the family" (4), WhatsApp blessing (5), coin toss (7) | **Personal engraving**: the link carries the guest's name (`?for=Shah+Family`) and it's cut into the stone on the first screen and printed on the last card. Every family gets their own link from one template. *Decision 3* |
| Guest-facing "language" controls: button (1–3), ribbons (4), temple step marks (5), plant markers (7) | **Two letters set in the top corner, like a hotel menu**: EN · हि, in small caps |
| Palettes: maroon/peach/cream/sindoor/marigold (1); bottle green/rani/haldi (2); chuna/indigo/sindoor/teal (3); kraft/ivory/aasmani/pista/lilac/coral/charcoal/silver (4); kajal/basalt/lapis/oat/olive/clay/hibiscus (5); paper/ink/bronze/brick (6); pastel lavender/blush/sage/ivory (7) | **New palette in §2.** Travertine, bone, smoke and aubergine-black ink. I checked the hex values against every earlier palette: the nearest earlier colour is design 6's paper `#F3EFE7`, so bone is set warmer and darker at `#E7DCCB` |
| Fonts: Cinzel, Cormorant, Mulish, Noto Serif Gujarati, Hind Vadodara (1); Rasa, Farsan, Tiro (2); Bodoni Moda, Spectral (3); Fraunces, Anek, Mogra (4); Eczar, Martel, Shrikhand, Noto Sans Gujarati (5); Instrument Serif/Sans, Rozha One, Mukta Vaani, Hind (6); Pinyon Script, Marcellus, Jost, Baloo (7) | **Newsreader** (display, with its optical sizes and italics), **Hanken Grotesk** (small-caps labels and body), **Gotu** (Hindi). None used before. No script font anywhere |
| Names/places: Amit & Ami, Rajkot; Devraj & Gauri, Rajkot; Kavya & Dhruv, Vadodara; Nirali & Harsh, Surat; Parth & Jinal, Rajkot; Ishita & Kabir, Ahmedabad | Dummy data: **Meher & Vihaan, Alibaug, 8–9 January 2028**, the Sethna & Malhotra families |

What's still shared, because every invite needs it: names, dates, venues, a Google Maps button and a language switch.

---

## 1. Research findings

### 1.1 What "expensive" looks like on the web right now
- Luxury sites win through **restraint**: generous white space, a strict type hierarchy borrowed from magazines, and *not* putting every detail on the first screen. The most common mistake is information overload ([David's Bridal luxury manifesto](https://www.davidsbridal.com/content/luxury-wedding/designing-digital-elegance-the-luxury-wedding-website-manifesto)).
- **Aman** is the reference point: a sand-toned palette, classical proportions, very large photographs, and simplified navigation. Their agency says the big photos *are* the brand ([Nucleus: Aman case study](https://www.nucleus.co.uk/work/aman-website-design), [Nucleus: architecture of digital luxury](https://www.nucleus.co.uk/opinion/The-Architecture-Of-Digital-Luxury), [EHL on Aman's minimalism](https://insights.ehl.edu/aman-hospitality?hs_amp=true)).
- A useful warning from the same analysis: the Aman look *with stock photos* reads as a generic template ([shadcn design read of Aman](https://www.shadcn.io/design/aman/raw)). So the photographs must be specific and consistent, all shot "by one photographer on one day" (§4).
- Showcases checked: [Awwwards luxury category](https://www.awwwards.com/websites/luxury/), [DesignRush best luxury sites 2026](https://www.designrush.com/best-designs/websites/luxury).

### 1.2 What the top paper stationers are doing in 2026
- **Quiet luxury and editorial type**: high-contrast serifs, tight spacing, asymmetric magazine-cover layouts ([StationeryHQ 2026 guide](https://www.stationeryhq.com/pages/top-5-wedding-invitation-trends-for-2026-design-print-and-production-guide), [Julia Kay: luxury trends 2026](https://juliakaydesign.com/blogs/juliakaydesign/luxury-wedding-invitation-trends-for-2026-couples)).
- **The paper is the design**: cotton stock, deckled edges, blind emboss ([StationeryHQ](https://www.stationeryhq.com/pages/5-wedding-stationery-trends-for-2026-and-how-to-print-them-professionally), [Design & Paper: tactile paper, quiet luxury](https://www.designandpaper.com/?p=191074)).
- **Hospitality branding**: suites that look like a boutique hotel or restaurant identity ([The Knot](https://www.theknot.com/content/wedding-dress-invitation-style), [The Wed: 2026 stationery trends](https://thewed.com/magazine/major-wedding-stationery-signage-trends-for-2026)). This is the core idea of design 8.
- **Whole-suite thinking**: the wedding gets one identity (monogram, type, colours) used everywhere ([StationeryHQ](https://www.stationeryhq.com/pages/the-top-2026-wedding-invitation-trends-you-ll-see-everywhere), [Who What Wear 2026](https://www.whowhatwear.com/uk/living/wedding/wedding-trends-2026)).

### 1.3 The Indian top end
- India's couture invitation houses (e.g. Ravish Kapoor) sell boxes made of glass, tile and stone, price on request ([Outlook India](https://www.outlookindia.com/society/heady-invites-news-270935), [Everything Experiential interview](https://everythingexperiential.com/article/luxury-invitations-ravish-kapoor-and-edc-103585), [WedMeGood box roundup](https://wedmegood.com/blog/13-wedding-invitation-boxes-that-made-us-stop-and-stare)). The lesson: at the top, the invite feels like a **heavy object**. A stone slab you hold your thumb on gives that weight on a phone.
- The digital market is cheap and samey: Fiverr builds from €40, studios up to about £400 ([Fiverr example](https://fiverr.com/rana_saad2/build-a-luxury-interactive-digital-wedding-invitation-website), [Aurelia London](https://bridebook.com/uk/wedding-stationery/aurelia-london-greater-london-csW8epdnMY)). Almost all of them are scrolling pages with a script font, gold and RSVP. That's the gap.

### 1.4 How I'll keep it from looking like AI slop
Things I will **not** do: purple-pink gradients, glass blur cards, floating particles, glowing buttons, emoji, sparkle icons, a centred script name over a soft-focus photo, "Join us as we celebrate our love story" copy, every heading fading up the same way, rounded pill buttons everywhere, AI photos with plastic skin or six fingers.

Things I **will** do: an off-centre 6-column grid where text hangs from a hairline rule; one serif doing all the talking at extreme sizes (the names about 30% of screen height); real copy written like a hotel invitation; photos with no faces (hands, backs, architecture, objects) so nothing looks generated; one motion idea (weight) used everywhere instead of ten effects.

---

## 2. Look

- **Palette:** Travertine `#CBB89D` · Bone (cards) `#E7DCCB` · Vein (rules, light text) `#A39581` · Smoke `#6E665E` · Aubergine-black ink `#231820` (all text). No accent colour: the only extra colour comes from the photos (sea grey-blue, dusk amber).
- **Type:** Newsreader Display for names and big numerals (light weight, italic for the "&" and the event names); Hanken Grotesk in spaced small caps for labels like `SATURDAY · 8 JAN · 17:30`; Gotu for Hindi.
- **Surfaces:** a real travertine photo (with its holes and veins) for the opener; a cotton-paper texture with a deckled edge for every card; text letterpressed into the card with a soft inner shadow.
- **Motion:** everything has weight. Cards lift with a slight tilt, follow the thumb, and drop with a soft settle. Durations around 600–900 ms, one easing curve throughout. Reduced-motion: no zoom, cards cross-fade.

---

## 3. The experience, screen by screen (phone first, 9:16)

### Screen 1 · The stone (first frame of the reel)
- Full-screen travertine. The monogram **M V** is cut deep in the centre (realistic engraving: dark inner walls, a light catch on the top edge).
- Below it, small and engraved: *Reserved for* **the Shah family** (from the link). Without a name it says *Reserved for you*.
- One line at the bottom in small caps: `PRESS & HOLD`. A thin ring fills around the thumb while holding (about 1.2 s), so it feels deliberate, like turning a key.

### Screen 2 · Through the letter (the "wow", about 2.5 s)
- Light floods into the engraving. The camera pushes into the hollow of the **M**. The stone grows past the screen edges, and the inside of the letter becomes a window onto the hero photo: the villa on the cliff at dusk, sea behind.
- The names set themselves on the photo, very large and off-centre: **Meher** on one line, an italic *&*, **Vihaan** on the next. Below, in small caps: `ALIBAUG · 8—9 JANUARY 2028`.
- One quiet line: *The Sethna and Malhotra families request the pleasure of your company for a weekend by the sea.*
- A small card edge peeks up from the bottom: the stack.

### Screens 3–8 · The card stack
Each card is a full-screen cotton card: photo on the top 55%, letterpress text below. Flick up or sideways to send it off; it tilts and leaves, and the next card is already underneath. Counter `03 / 08` top right.

| Card | Photo (no faces) | On the card |
|---|---|---|
| The weekend | Linen napkin and a tuberose stem on stone | A two-line note from the couple, and the weekend at a glance: four rows of day · time · event |
| Mehendi | Hands resting on a linen tablecloth in shade, henna half-finished | Friday 8 Jan · 13:00 · The Garden Courtyard · Maps button · one line: *Long lunch, longer conversations* |
| Sangeet | Villa terrace at night, lanterns, empty dance floor | Friday 8 Jan · 20:00 · The Terrace · Maps · *Dress: black tie, Indian or Western* |
| The Wedding | A low stone platform on the lawn facing the sea, white flowers only, morning | Saturday 9 Jan · muhurat 10:42 · The Sea Lawn · Maps |
| Reception | Long candle-lit table at dusk, seen from the end | Saturday 9 Jan · 19:30 · The Pavilion · Maps |
| Getting there | Aerial-style view of the coastline and ferry | Ferry from Gateway of India, drive times, where to stay, two concierge contacts with Call and WhatsApp |
| With love | Plain bone card | The blind-embossed monogram, families' and parents' names, and *We have kept a place for* **the Shah family**. A small link: `Read again` |

### Things that run across all screens
- **Language:** `EN · हि` top left. Hindi is set in Gotu with Hindi month names; `?lang=hi` opens it directly for elders.
- **Personal link:** `?for=Shah+Family` (any name). The seller makes one link per family in seconds.
- **`?demo` for sales reels:** plays the press-and-hold, the zoom, and flicks through every card at a steady pace, silent.
- **Fallback:** no JS or old phones get the same content as a plain vertical page.

---

## 4. Images to make in Google Flow (one download at a time)

All prompts share one "photographer brief": *editorial hotel campaign, medium-format digital, overcast-soft or low dusk light, muted sand and sea-grey palette, natural imperfections, no people's faces, no text.* Same brief for every image so they look like one shoot.

| File | Shape | What |
|---|---|---|
| `stone.jpg` | 9:16 | Flat, evenly lit travertine slab, real pores and veins, nothing on it (the engraving is drawn in code) |
| `cotton.jpg` | 9:16 | Bone cotton paper close-up with a deckled edge |
| `hero-villa.jpg` | 9:16 | Low modern stone villa on a cliff at dusk, sea behind, warm windows |
| `weekend.jpg` | 4:5 | Linen napkin and one tuberose stem on travertine |
| `mehendi.jpg` | 4:5 | Hands on linen in dappled shade, henna half done, cropped at the wrists |
| `sangeet.jpg` | 4:5 | Terrace at night, paper lanterns, empty floor |
| `wedding.jpg` | 4:5 | Stone platform on a sea lawn, white flowers, morning haze |
| `reception.jpg` | 4:5 | Long candle-lit table at dusk |
| `getting-there.jpg` | 4:5 | Coastline from above with a small ferry |
| `og-cover.jpg` | 1200×630 | Screenshot of screen 2, not generated |

---

## 5. Build plan (only after you approve)
- Folder `invitation-8-maison/` with `index.html`, `images/`, `build-single.js`, `image-prompts.md`, like the others.
- One data block at the top holds all text in English and Hindi, the events and the photos. A new couple means editing that block only.
- The engraving, the mask-zoom and the card physics are plain CSS/SVG/JS with no library, so it stays light for WhatsApp's browser. Target under 1.8 MB, tested at 375×812.

---

## 6. Decisions for you
1. **Opener:** press-and-hold the stone and zoom through the monogram (my recommendation), or a simple tap?
2. **Place and couple:** Meher & Vihaan, Alibaug, 8–9 January 2028, a cliff-top villa by the sea. OK, or would you rather have a different destination (e.g. Udaipur, Goa, Lake Como)?
3. **Personal guest name in the link** (`?for=Shah+Family`): keep it? It's the main "premium" feature that's new to this design.
4. **Languages:** English + Hindi only. Nearly every Gujarati Google font has been used in designs 1–7, so Gujarati would mean reusing one. Skip Gujarati here, or reuse a font?
