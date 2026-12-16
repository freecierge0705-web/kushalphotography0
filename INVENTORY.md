# Khush Patel Photography — Original Site Asset & Structure Inventory
Source: https://khushpatelphotography.com/ (React CRA build, Tailwind, Framer Motion, Lenis smooth-scroll, PostHog analytics)
Inspected via: live HTML, /static/js/main.56105093.js, /static/css/main.bc246da2.css (not guessed)

## Stack signals
- React (create-react-app bundle), Tailwind utility classes, Framer Motion (motion.div/article, whileInView, AnimatePresence popLayout)
- Lenis.js for smooth scrolling
- PostHog analytics script (not to be reproduced)
- Easing curve used throughout: cubic-bezier(.16,1,.3,1)
- Breakpoints: Tailwind defaults — sm 640 / md 768 / lg 1024 / xl 1280

## Fonts (Google Fonts, exact)
- Display headings: Syncopate (400,700) — class font-syncopate
- Body copy: IBM Plex Sans (300,400,500,600) — class font-plex
- Labels/mono/nav/meta: JetBrains Mono (400,500) — class font-jetmono

## Colors
- Background: #000 (black)
- Borders: #333, #222
- Muted label text: #808080
- Body paragraph text: #B5B5B5
- Secondary muted: #A0A0A0, #777, #4A4A4A
- Placeholder/empty tile bg: #111111
- Darkest bg variant: #0A0A0A

## Noise texture (exact, recovered from CSS)
.noise:after { background-image: url("data:image/svg+xml;charset=utf-8,<svg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'><filter id='a'><feTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2' stitchTiles='stitch'/></filter><rect width='100%' height='100%' filter='url(%23a)'/></svg>"); content:""; inset:0; opacity:.07; pointer-events:none; position:absolute; }
Applied over: hero video overlay, empty/placeholder project tiles.

## Favicon
/favicon.svg (downloaded)

## Media assets (all downloaded to assets/media/, originals, same filenames)
Video:
- /media/hero-reel.mp4 — hero background video, class: absolute inset-0 w-full h-full object-cover brightness-[0.35], autoplay muted loop playsInline, poster=/media/hero-poster.jpg
- /media/illenium-loop.mp4 — hover-reveal video on "ILLENIUM — INDIA TOUR 2024" project tile only (data-media-slot="hover-video", autoplay muted loop playsInline, preload=none)

Images (.webp unless noted), 36 total — thumbnails for the 28 project tiles + 5 field strip + portrait + hero poster + illenium thumb:
hero-poster.jpg, illenium-thumb.jpg, khush-portrait.webp, khush-wide.webp,
photo-shadow-study.webp, photo-terracotta-door.webp, photo-skyline-knits.webp, photo-denim-paisley.webp,
fashion-color-block.webp, beauty-jeweled-1/2/3.webp, retouch-eye.webp,
concert-sunburn-pyro.webp, concert-dvlm-mumbai.webp, concert-co2-cannons.webp, concert-mid-air.webp,
concert-palm-tree.webp, concert-hardwell.webp, concert-fireworks.webp, concert-teal-haze.webp,
concert-day-crowd.webp, concert-sunburn-lasers.webp, concert-spotlight-decks.webp,
city-griffith-dusk.webp, city-griffith-frame.webp, city-la-river-mono.webp, city-santa-monica-pier.webp,
city-sixth-street.webp, land-desert-storm.webp, land-city-veil.webp,
field-crew-sunburn.webp, field-the-pit.webp, field-pole-cam.webp, field-show-day.webp, field-leap-riyadh.webp

No standalone audio files exist — the "sound" toggle controls the hero <video>'s own muted state (video has embedded audio track), not a separate <audio> element.

## Exact project data array (28 items, in source order — recovered verbatim from bundle)
01 illenium-india-2024   "ILLENIUM — INDIA TOUR 2024"   role: DOP / Edit & Grade                         cat: Filmmaking      thumb: illenium-thumb.jpg   hoverVideo: illenium-loop.mp4
02 shadow-study          "SHADOW STUDY"                  role: Photographer / Retoucher                   cat: Fashion         thumb: photo-shadow-study.webp
03 terracotta-door       "TERRACOTTA DOOR"                role: Photographer                               cat: Fashion         thumb: photo-terracotta-door.webp
04 retouch-series        "RETOUCH SERIES"                 role: Digital Retoucher — Photoshop               cat: Post-Production thumb: retouch-eye.webp
05 skyline-knits         "SKYLINE KNITS"                  role: Photographer                               cat: Fashion         thumb: photo-skyline-knits.webp
06 denim-paisley         "DENIM & PAISLEY"                 role: Photographer / Retoucher                   cat: Fashion         thumb: photo-denim-paisley.webp
07 sunburn-pyro          "SUNBURN '23 — PYRO"             role: Concert Photographer                       cat: Concerts        thumb: concert-sunburn-pyro.webp
08 dvlm-mumbai           "DVLM — MUMBAI"                  role: Concert Photographer                       cat: Concerts        thumb: concert-dvlm-mumbai.webp
09 co2-cannons           "CO2 CANNONS"                    role: Concert Photographer                       cat: Concerts        thumb: concert-co2-cannons.webp
10 mid-air               "MID-AIR — MAINSTAGE"            role: Concert Photographer                       cat: Concerts        thumb: concert-mid-air.webp
11 palm-tree-fest        "PALM TREE FEST"                 role: Concert Photographer                       cat: Concerts        thumb: concert-palm-tree.webp
12 color-block-7819      "COLOR BLOCK — 7819"             role: Photographer — Published Editorial         cat: Fashion         thumb: fashion-color-block.webp   focus: object-left
13 jeweled-gaze-1        "JEWELED GAZE I"                 role: Photographer / Retoucher — Published       cat: Fashion         thumb: beauty-jeweled-1.webp
14 jeweled-gaze-2        "JEWELED GAZE II"                role: Photographer / Retoucher — Published       cat: Fashion         thumb: beauty-jeweled-2.webp
15 jeweled-gaze-3        "JEWELED GAZE III"               role: Photographer / Retoucher — Published       cat: Fashion         thumb: beauty-jeweled-3.webp
16 griffith-dusk         "GRIFFITH — DUSK"                role: Photographer                               cat: Landscape       thumb: city-griffith-dusk.webp
17 griffith-frame        "GRIFFITH — FRAMED"              role: Photographer                               cat: Landscape       thumb: city-griffith-frame.webp
18 la-river-mono         "LA RIVER — MONO"                role: Photographer                               cat: Landscape       thumb: city-la-river-mono.webp
19 santa-monica-pier     "SANTA MONICA PIER"              role: Photographer                               cat: Landscape       thumb: city-santa-monica-pier.webp
20 sixth-street          "SIXTH STREET VIADUCT"           role: Photographer                               cat: Landscape       thumb: city-sixth-street.webp
21 hardwell-sunburn      "HARDWELL — SUNBURN GOA"         role: Concert Photographer                       cat: Concerts        thumb: concert-hardwell.webp
22 sunburn-fireworks     "SUNBURN — FIREWORKS"            role: Concert Photographer                       cat: Concerts        thumb: concert-fireworks.webp
23 teal-haze             "TEAL HAZE"                      role: Concert Photographer                       cat: Concerts        thumb: concert-teal-haze.webp
24 palm-tree-day         "PALM TREE — DAY CROWD"          role: Concert Photographer                       cat: Concerts        thumb: concert-day-crowd.webp
25 sunburn-lasers        "SUNBURN GOA — LASERS"           role: Concert Photographer                       cat: Concerts        thumb: concert-sunburn-lasers.webp
26 spotlight-decks       "SPOTLIGHT — ON THE DECKS"       role: Concert Photographer                       cat: Concerts        thumb: concert-spotlight-decks.webp
27 desert-storm          "DESERT STORM"                   role: Photographer                               cat: Landscape       thumb: land-desert-storm.webp
28 city-veil             "CITY VEIL — DUSK"               role: Photographer                               cat: Landscape       thumb: land-city-veil.webp

Filters, in order: All, Fashion, Filmmaking, Concerts, Landscape, Post-Production

## Work grid (exact Tailwind structure — NOT a masonry grid)
Container: grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-px   (1px seam gaps, no outer rounding)
Each tile: aspect-[4/5], ring-1 ring-[#222], bg-black, cursor-zoom-in, group
  - img/video: class "magnet absolute inset-0 w-full h-full object-cover" + per-item focus override (e.g. object-left for color-block-7819)
  - mousemove sets --mx/--my CSS custom properties (percent position) on the tile → used for a magnetic/spotlight hover effect
  - enter/exit via Framer Motion AnimatePresence mode="popLayout": initial {opacity:0,scale:.97} → animate {opacity:1,scale:1} → exit {opacity:0,scale:.97}, duration .45s, ease [.16,1,.3,1]
  - tiles with no thumb show a placeholder: bg #111111 + .noise overlay, huge outlined index number, centered icon
Lightbox: image animates initial{scale:.94,opacity:0} → animate{scale:1,opacity:1}, duration .35s, same ease; caption "TITLE — ROLE" below in JetBrains Mono, tracked uppercase.

## Hero section (exact)
- <video data-testid="hero-video" src=hero-reel.mp4 poster=hero-poster.jpg autoplay muted loop playsInline class="absolute inset-0 w-full h-full object-cover brightness-[0.35]">
- Overlay: absolute inset-0 bg-black/40 + .noise
- Corner bracket decorations (border-t/border-l etc.) at four corners, offset top-24/bottom, left/right-6 md:10
- H1: "CAPTURING LIGHT. / CRAFTING MOTION. / OBSESSED WITH THE DETAILS." (3 lines, Syncopate)
- Intro paragraph (IBM Plex Sans) — exact copy captured in snapshot
- Featured line: "ILLENIUM — INDIA TOUR 2024 (AFTERMOVIE)"
- "SCROLL" cue, coordinates "34.0522° N / 118.2437° W", sound toggle button (SOUND OFF/ON) — toggles video.muted, no separate audio element

## About / Behind the Lens
- Portrait image: khush-portrait.webp (grayscale-styled per CSS treatment observed in current markup/photo), caption "KHUSH PATEL — LOS ANGELES"
- "FEATURED IN" press links (4, real URLs): Voyage LA, Canvas Rebel, Bold Journey, Shoutout LA (verbatim hrefs captured)
- 3 blocks: 01 Origins / 02 Philosophy / 03 Practice (verbatim long-form copy captured in snapshot — must reuse exactly, not paraphrase)
- Stats: 75+ Artists shot worldwide / 10+ Magazines published / 05 Countries on tour

## Field strip ("In the field — on assignment")
Grid: grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-px bg-[#222] border border-[#222], each figure aspect-square
Captions: "CREW HUDDLE — SUNBURN, IN", "IN THE PIT — SUNBURN", "POLE CAM — MAINSTAGE", "SHOW DAY — LOAD-IN", "LEAP TECH — RIYADH, KSA"
Images: field-crew-sunburn.webp, field-the-pit.webp, field-pole-cam.webp, field-show-day.webp, field-leap-riyadh.webp

## Artist roster marquee/list
Heading: "IN GOOD COMPANY — 62 ARTISTS AND COUNTING" + full name list (captured verbatim in snapshot, 62 names incl. Illenium, Martin Garrix, Tiësto, Marshmello, Swedish House Mafia, etc.)

## Contact
Email: khushpatel075@gmail.com · Instagram: @khushpatelphotography (https://instagram.com/khushpatelphotography)
Booking form: toggle "BOOK A DATE" / "GENERAL ENQUIRY", fields Name*, Email*, Shoot Type (select: Concert/Festival, Fashion/Editorial, Music Video, Commercial, Portrait Session, Other), Preferred Date, Project Details*, hidden honeypot field, submit "SEND REQUEST"
Footer: "© 2026 KHUSH PATEL PHOTOGRAPHY" · "LOS ANGELES, CA — 34.0522° N, 118.2437° W" · "BACK TO TOP"

## Reveal/scroll animation pattern (consistent across sections)
Framer Motion whileInView: initial {opacity:0, y:40} → {opacity:1, y:0}, viewport once:true margin "-60px"/"-80px", transition duration .8s, ease [.16,1,.3,1], staggered delay = 0.1 * index for sibling lists.

## Not yet directly observed (treat as unknown, do not invent)
- Exact grayscale/duotone filter value on portrait image (approximate from current visual only)
- Exact menu overlay open/close animation easing (not found in excerpted bundle regions)
