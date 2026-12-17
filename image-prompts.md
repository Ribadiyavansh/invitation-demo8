# Images for design 8 · Maison Travertine

Everything here comes from Google Flow (Nano Banana, 2K), was resized and compressed into `images/`, and had Flow's small four-point sparkle watermark (bottom right) patched over with nearby texture in Python (PIL).

The engraved monogram, the engraved guest name, the tap mark, the zoom through the letter, the deckled card edge, the letterpress text and the blind-embossed monogram are **SVG/CSS inside `index.html`**. None of them are in the images, so a new couple only needs new text.

| File | Used for |
|---|---|
| `stone.jpg` | The travertine slab on the opening screen |
| `cotton.jpg` | Cotton-paper texture on every card |
| `hero-villa.jpg` | Seen through the monogram, then full screen behind the names |
| `weekend.jpg` | Card 1 · The weekend |
| `mehendi.jpg` | Card 3 · Mehendi |
| `sangeet.jpg` | Card 4 · Sangeet |
| `wedding.jpg` | Card 5 · The Wedding |
| `reception.jpg` | Card 6 · Reception |
| `getting-there.jpg` | Card 10 · Getting there |
| `g1.jpg` … `g6.jpg` | Card 7 · Before the wedding (gallery): café, Hampi, the ring, monsoon walk, balcony chai, dance practice. Replace with the couple's own pre-wedding photos |
| `og-cover.jpg` | Link preview: a screenshot of the page (see below) |

## Shared photographer brief (added to every photo prompt)

Editorial luxury hotel campaign photograph, medium-format digital camera, natural light only, muted palette of warm sand, travertine beige, bone white, sea grey-blue and soft dusk amber, calm and spacious composition with a lot of empty space, real textures and small natural imperfections, gentle shadows, no people's faces, no text, no logos, no watermark, no border, not CGI, not glossy, not HDR, no lens flare.

## Prompts

**stone.jpg (9:16).** Flat, straight-on photograph of a single slab of honed warm beige travertine filling the whole frame edge to edge, natural horizontal veins and small open pores, even soft daylight from the top left, very subtle falloff toward the corners, nothing carved or written on it, no objects.

**cotton.jpg (9:16).** Flat top-down close-up of a blank sheet of thick bone-white cotton rag paper filling the whole frame edge to edge, soft visible fibres and a gentle felt texture, perfectly even soft daylight, no shadows, no marks, no edges, no objects.

**hero-villa.jpg (9:16).** A low, modern single-storey villa built from pale travertine stone and glass, standing on a grassy cliff above a calm grey-blue sea at dusk on the Konkan coast of India. Warm light glows from the long windows, two tall coconut palms to one side, a long reflecting pool in front catching the sky. The building sits in the lower 40% of the frame; the upper half is quiet dusk sky fading from soft amber at the horizon to grey-blue. No people.

**weekend.jpg (4:5).** Still life on a honed travertine tabletop: a folded off-white linen napkin and a single long stem of white tuberose lying diagonally across it, soft window light from the left, long gentle shadow, lots of empty stone around.

**mehendi.jpg (4:5).** Close crop of a woman's two hands resting palms up on an off-white linen tablecloth in dappled shade, fine traditional henna on one palm finished and the other palm only half done, a small henna cone lying beside them, cropped at the wrists, no jewellery except one thin gold ring, no face.

**sangeet.jpg (4:5).** A wide stone terrace of a seaside villa at night, rows of round white paper lanterns strung overhead glowing warm, an empty polished stone dance floor, a few low cushioned benches at the edges, the dark sea and a sliver of moon beyond. No people.

**wedding.jpg (4:5).** A low square platform of pale stone on a green lawn at the edge of a cliff, four slender posts wrapped only in white flowers and fresh green leaves, a calm sea behind in soft morning haze, a few white petals on the grass. No people, no gold, no marigold, no fabric drapes.

**reception.jpg (4:5).** A very long dining table on a lawn at dusk seen from one end, plain off-white linen tablecloth, dozens of slim white candles in clear glass, low arrangements of white flowers and green leaves, empty chairs, the sea and the last amber light on the horizon. No people.

**getting-there.jpg (4:5).** High aerial view of a quiet rocky Konkan coastline in soft morning light, a small white passenger ferry leaving a long wake across grey-blue water toward the shore, coconut palms along the coast. No text.

**Gallery (g1–g6, 4:5, one message to Flow).** Six separate images of the same young Indian couple (she has shoulder-length wavy dark hair, he has short dark hair and a trimmed beard), candid, faces turned away or in soft profile: 1) laughing across a marble café table in an old Mumbai art district; 2) from behind on granite boulders at sunrise over Hampi; 3) joined hands with a solitaire ring on linen by the sea; 4) walking away under one black umbrella on a wet seafront in the monsoon; 5) a teak balcony table with two cups of chai and a newspaper, his hand on the paper and hers lifting a cup, no feet (the first version had tangled legs and was replaced); 6) practising a dance in an empty sunlit room.

## Remaking the link preview for a new couple

With a local server running in the repo folder (`python -m http.server 8778`):

```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --hide-scrollbars --window-size=1200,630 --virtual-time-budget=6000 --screenshot=og.png "http://localhost:8778/invitation-8-maison/?og"
```

Save `og.png` as `images/og-cover.jpg`, then run `node build-single.js`.

## Handy links

- `?for=Shah+Family`: engraves that name on the stone and prints it on the last card. Without it the stone says "Reserved for you".
- `?lang=hi`, `?lang=en`: open in one language.
- `?open`: skip the stone (for checking the page).
- `?at=7`: open straight at card 7 (any number 1–11).
- `?demo`: taps the stone, flies through the letter and scrolls through every card (and the gallery) by itself, for screen-recording a sales reel.
- `?og`: the still frame used for the link preview.
