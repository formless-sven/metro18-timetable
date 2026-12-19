---
version: alpha
name: Ribbon Mile
description: "A sporty, calm iOS training style: cool chalk canvas, white cards, and green-black ink slabs that hold the map and the week. Numbers are set in compressed heavy SF Pro at billboard size; labels are tiny expanded caps. One teal-to-citron-to-orange 'effort ribbon' colours every route, bar and zone, and citron is the single highlight fill."
colors:
  primary: "#10140F"
  accent: "#D6F53D"
  light:
    canvas: "#F1F2EC"
    surface: "#FFFFFF"
    ink: "#10140F"
    ink-raised: "#1C221A"
    well: "#E6E9DE"
    hairline: "#E0E3D8"
    text: "#10140F"
    secondary: "#5A6056"
    tertiary: "#979D91"
    citron: "#D6F53D"
    effort-easy: "#1FBFA8"
    effort-steady: "#D6F53D"
    effort-hard: "#FF6A33"
    effort-max: "#E8322A"
    effort-recovery: "#BFE3DC"
    map-park: "#1D2A1C"
    map-water: "#1B2F3A"
  dark:
    canvas: "#0B0E0A"
    surface: "#161B15"
    ink: "#F1F2EC"
    ink-raised: "#1C221A"
    well: "#232A21"
    hairline: "#2A3127"
    text: "#F1F2EC"
    secondary: "#A4AA9E"
    tertiary: "#6D7368"
    citron: "#D6F53D"
    effort-easy: "#1FBFA8"
    effort-steady: "#D6F53D"
    effort-hard: "#FF6A33"
    effort-max: "#F0463E"
    effort-recovery: "#3C5A55"
    map-park: "#1D2A1C"
    map-water: "#1B2F3A"
typography:
  billboard: { fontFamily: SF Pro Compressed, fontSize: 104px, fontWeight: 800, lineHeight: 0.95, letterSpacing: -1px }
  figure-xl: { fontFamily: SF Pro Compressed, fontSize: 88px, fontWeight: 800, lineHeight: 0.95, letterSpacing: -0.5px }
  figure-l: { fontFamily: SF Pro Compressed, fontSize: 72px, fontWeight: 800, lineHeight: 0.95, letterSpacing: -0.5px }
  figure-m: { fontFamily: SF Pro Compressed, fontSize: 30px, fontWeight: 700, lineHeight: 1.0 }
  figure-s: { fontFamily: SF Pro Compressed, fontSize: 17px, fontWeight: 700, lineHeight: 1.0 }
  screen-title: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -1px }
  card-title: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.4px }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 600, lineHeight: 1.3 }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.3 }
  cap: { fontFamily: SF Pro Expanded, fontSize: 10px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0.9px }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  bar: 8px
  day-bar: 11px
  tile: 20px
  map: 22px
  card: 28px
  hero: 34px
  pill: 9999px
spacing:
  margin: 20px
  card-padding: 20px
  card-gap: 14px
  row-gap: 7px
  button-height: 56px
  icon-button: 44px
  tab-height: 68px
  bottom-inset: 120px
---

# Design System: Ribbon Mile (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode.

## 1. Visual Theme & Atmosphere

Ribbon Mile looks like a race bib laid on a chalk-white table: a pale, slightly green canvas (`#F1F2EC`), white cards, and a few **green-black ink slabs** (`#10140F`) that carry the things an athlete looks at first — the week, the map, the fitness curve. It is confident without shouting: no photos, no gradients on backgrounds, no decorative illustration.

The signature is the **effort ribbon**. One gradient — teal `#1FBFA8` (easy) → citron `#D6F53D` (steady) → orange `#FF6A33` (hard) — is the only way intensity is ever shown. It strokes every route on the dark map tile, fills the week's day bars, colours splits and heart-rate zones, and rings the avatar of anyone who is out training right now. Learn it once on the home screen and every other chart reads itself.

**Key Characteristics:**
- Chalk canvas `#F1F2EC`; white cards at 28pt continuous radius with a barely-there shadow (`ink 4% / r16 / y6`)
- Ink slabs `#10140F` for the week hero (34pt radius), map tiles (22–30pt) and the fitness card
- Effort ribbon teal → citron → orange, always in that order, always meaning easy → hard
- Compressed 800-weight numerals up to 104pt; unit set smaller in the same face at 50% strength
- Citron `#D6F53D` as the single highlight fill, always with ink text on top

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#10140F`: all primary text and numerals, hero slabs, map ground, primary buttons, tab capsule, the most recent bars in a chart.
- **Secondary** `#5A6056`: metadata, units, supporting sentences.
- **Tertiary** `#979D91`: caps labels, axis labels, timestamps. Never used for interactive text.
- **Canvas** `#F1F2EC`: the only screen background; also the track behind split bars.
- **Surface** `#FFFFFF`: cards, metric tiles, circular icon buttons, segmented-control shell.
- **Well** `#E6E9DE`: inactive bars, ring tracks, quiet chips and icon wells.
- **Hairline** `#E0E3D8` (1pt): outlines of white controls sitting on canvas, card dividers.

### Effort ribbon (semantic, never decorative)
- **Easy** `#1FBFA8` — zone 2, easy days, warm-up and cool-down blocks, readiness ring.
- **Steady** `#D6F53D` — zone 3, tempo work, the planned session.
- **Hard** `#FF6A33` — zone 4, long or hard days, fastest splits, live dot, streak flame.
- **Recovery** `#BFE3DC` and **Max** `#E8322A` — zones 1 and 5 only; never outside a zone chart.

### Citron discipline
Citron is both the middle of the ribbon and the app's highlight. As a highlight it appears at most three times per screen: the current/selected marker, one badge, and the action glyph (play circle, record button). Text on citron is always Ink (13.6:1). Citron is never used as text on white.

## 3. Typography & Hierarchy

Numbers are compressed heavy SF Pro, set very large so a distance reads at arm's length; labels are 10pt expanded caps — the timing-board contrast of tall figures and wide small print.

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Billboard | SF Pro Compressed | 104pt | 800 | −1 | The week's distance on the home hero |
| Figure XL | SF Pro Compressed | 88pt | 800 | −0.5 | Activity distance on detail |
| Figure L | SF Pro Compressed | 72pt | 800 | −0.5 | Period total on Training |
| Figure M | SF Pro Compressed | 26–38pt | 700 | 0 | Stat trios, fitness values, records |
| Screen title | SF Pro | 30–34pt | 700 | −0.8/−1 | One per screen, top-left |
| Card title | SF Pro | 18–20pt | 700 | −0.3/−0.4 | Activity names, card heads |
| Meta | SF Pro | 11.5–13.5pt | 500 | 0 | Time, place, units |
| Cap | SF Pro Expanded | 9–10pt | 600 | +0.9 | Uppercase label above a figure |

Principles: every figure is compressed, every label above a figure is expanded caps, everything else is standard width. Units sit on the figure's baseline, smaller and lighter. Sentence case for titles and buttons; caps only for the micro label role.

## 4. Component & Surface Craft

- **Week hero (ink slab)**: 34pt radius, 22pt padding. Cap label + phase chip (white 10% capsule) · billboard distance with unit · citron percent badge and goal caption right-aligned · seven day columns · 1pt white-10% rule · three-stat row. A 46pt-wide white-5% route silhouette sits behind as texture.
- **Day column**: value (Figure S) / bar in a 74pt well / weekday letter in a 24pt circle. Done = solid effort colour, 11pt radius. Rest = 14×6pt white-16% capsule. Today (planned) = dashed 1.5pt citron outline, letter on a citron circle.
- **White card**: 28pt radius, 14–20pt padding, soft shadow. Feed cards use 14pt padding so the map tile nearly reaches the card edge.
- **Map tile**: ink ground, clipped to 22pt (feed) or 30pt (detail). Route = 4–5pt ribbon stroke over a blurred citron glow; start = ink dot with white ring, finish = white dot with ink core. Overlays are white-12% capsules or one citron badge.
- **Session card**: 48pt citron icon tile, title, target figure; a three-block structure bar (10pt capsules, 4pt gaps); a full-width 56pt ink capsule button with a 44pt citron play circle inset on the right.
- **Tab capsule**: floating ink capsule, 68pt tall, 20pt side margins, shadow `ink 28% / r22 / y12`. Four items (white 50%; selected citron) around a 52pt citron record circle.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card gap 14–16pt; card padding 20pt (14pt for media cards, 16pt for small tiles).
- Each screen opens with one title row (title left, controls right, all 44pt tall), then exactly one dominant object: week slab, activity card, volume card, or map.
- One billboard figure per screen. Supporting figures step down to 26–38pt.
- Bottom content inset 120pt so content clears the floating tab capsule; detail uses 110pt for the action bar.

## 6. Data, Media & Interactive States

- **Weekly volume bars**: 8pt-radius columns, 7pt gaps. Older weeks Well, the selected period Ink, the current week Ink with a 22pt citron cap inset 3pt. Goal is a dashed tertiary line with a compressed label at the right edge. X labels are week numbers, sparse.
- **Fitness curve (ink slab)**: 3pt citron smooth line with a citron 30% → 0% area; fatigue is a 1.5pt orange dotted line; the latest point is an ink dot with a 3pt citron ring. Each series has a 6pt colour dot beside its cap label.
- **Zones**: one 22pt stacked bar, 3pt gaps, 6pt radius, ordered Z1→Z5 in ribbon colours; below it five columns of zone, percent, time.
- **Splits**: 26pt capsule rows on a canvas track; bar length grows with speed, colour steps teal → citron → orange by pace; pace is printed inside the bar in ink, heart rate right-aligned.
- **Chips and caps never wrap or truncate**: chip labels are fixed-size single lines; the kudos summary beside them is short ("You + 23"), and caps beside a figure stay under ~12 characters ("Today's plan").
- **Kudos**: off = Well capsule with ink label; on = ink capsule with citron label (feed) or citron capsule with ink label (detail bar). Pressed states scale to 0.97.

## 7. Do's & Don'ts

**Do**
- Use the ribbon in order and only for intensity; easy is always teal, hard is always orange.
- Put the route, the week and the fitness curve on ink; put everything else on white.
- Keep one billboard number per screen and let it be huge.

**Don't**
- Don't use citron as text on white or as a large background area.
- Don't introduce a new hue for sport type — sports are told apart by glyph.
- Don't use red or green for good/bad deltas; red exists only as zone 5.
- Don't use photos, map screenshots, system `List` styles or nav bars.
