---
name: space-astronomy-playbook
description: "Niche playbook for space and astronomy YouTube channels, documentaries and Shorts: positioning, audience levels, content pillars, evergreen and mission-calendar topic ideas, authoritative data sources (NASA, ESA, JPL Horizons, NASA Exoplanet Archive, Minor Planet Center, SIMBAD, arXiv astro-ph, ADS), image licensing, scale and colour disclosure rules (artist's impression vs real data, false colour, exaggerated scale), orbital mechanics sanity checks, and routing to cinematic 3D, scale-comparison and flat-science styles. Use when the user says \"space video\", \"astronomy channel\", \"like Astrum\", \"black hole explainer\", \"planet flyby\", \"how big is the universe\", \"exoplanet video\", \"mission explainer\", \"rocket launch explainer\", \"cosmic scale\". It composes sibling skills; it does not draw scenes itself."
---

# Space & Astronomy Playbook

A niche system for making space videos that feel cinematic and stay scientifically honest. It plans the channel, sets data and imagery standards, handles scale and colour disclosure, and routes each beat to the sibling style that renders it.

## When to use

- Planning a space/astronomy channel, series or Shorts line.
- One video on a celestial object, phenomenon, mission, launch or cosmic scale.
- Checking orbital numbers, distances and imagery licences before production.

## When not to use

- You only need the 3D look: `astrum-space-cinematic-style` or `scale-comparison-3d-style` directly.
- Rocket engine internals as engineering: `branch-education-cutaway-style` (this playbook still supplies sources).
- Pure physics derivations (relativity maths): `math-channel-playbook` with `3blue1brown-style`.
- Space policy or geopolitics as news: `global-news-playbook`.

## Inputs

Ask once, batched:

1. Goal: channel plan, series, or one video (object / mission / phenomenon).
2. Audience level (S0-S3) and format (Short, 8-15 min, 20-40 min documentary).
3. Tone: awe-cinematic, playful-flat, or analytical.
4. Whether real mission imagery should be used (licences) or everything rendered.
5. Voice (own or ElevenLabs with direction) and aspect(s).

## Workflow

1. **Position** (channel plans): archetype, ladder, pillars; `channel-niche-strategy`. Gate: positioning approved.
2. **Series.** `templates/series-plan.md` with the mission calendar. Gate: series approved.
3. **Topic.** Central question phrased as wonder plus mechanism ("Why does Saturn have rings but Jupiter's are faint?"). Score with `topic-discovery`. Gate: topic approved.
4. **Data research.** Pull numbers from primary databases (table below), record query parameters and epoch in `research/ledger.md`; papers via ADS/arXiv; hand to `source-verification`. Run `references/data-and-scale.md` sanity checks. Gate: research direction approved.
5. **Outline.** Structure below with `story-architecture`; mark each visual as DATA, ARTIST'S IMPRESSION, SIMULATION or SCHEMATIC. Gate: outline approved.
6. **Script.** `retention-scriptwriting`; numbers rounded honestly with units both metric and an intuitive comparison. Gate: script approved.
7. **Voice sample.** `voiceover-direction` (calm, low-mid register, space for silence). Gate: voice sample approved.
8. **Style + sample.** Route via table; 10-20 s sample (usually the reveal or scale shot). Gate: style + sample approved.
9. **Build.** `storyboard-shot-planning`, `camera-direction-cinematics`; scenes per style. Gate: first full scene approved.
10. **Finish.** `sound-design-mix` (no sound in vacuum unless stylised and consistent; prefer music and low drones), `video-assembly-render`, `video-quality-review`, `youtube-publishing-kit` with image credits.

## Method

### Channel positioning

| Archetype | Promise | Signature |
| --- | --- | --- |
| The Cosmic Cinema | "Feel the scale and beauty, grounded in real data" | Slow cinematic 3D, long documentaries, ambient score |
| The Mission Desk | "What this spacecraft is doing and why it matters" | Mission explainers, launch previews, results breakdowns |
| The Curious Sky | "Questions you had as a kid, answered properly" | Flat-illustrated or playful 3D, mid-length, Shorts |

### Audience ladder

S0 no physics; analogies and scale comparisons. S1 school physics; gravity, light, orbits. S2 enthusiasts; spectra, magnitudes, orbital elements. S3 students; papers, uncertainties, models. Announce assumptions early.

### Content pillars

1. Worlds (planets, moons, small bodies). 2. Stars and their lives. 3. Extreme objects (black holes, neutron stars, supernovae). 4. Cosmic scale and cosmology. 5. Missions and instruments. 6. Observing from Earth (eclipses, meteor showers, what you can see tonight). 7. Spaceflight engineering and history.

### Evergreen series ideas

1. A flyby tour of every planet at true relative size and correct axial tilt.
2. How we know the distance to a star (parallax to standard candles ladder).
3. What a black hole would actually look like (lensing, photon ring, Doppler beaming) with a "simulation" label.
4. Why the Moon always shows the same face (tidal locking, with Earth-Moon to scale).
5. Life of a Sun-like star in 12 minutes.
6. How a gravity assist steals speed from a planet.
7. How exoplanets are found: transits, radial velocity, imaging, microlensing.
8. The scale of the solar system if the Sun were a football.
9. What colours in space images mean (filters, false colour, infrared).
10. Why rockets stage, and the rocket equation in pictures.
11. The cosmic microwave background: the oldest light.
12. Asteroid deflection: how a nudge years ahead changes an orbit.
13. Where the International Space Station is right now and why it seems to "fall around" Earth.
14. Saturn's rings: how thin, how old (presenting the scientific debate honestly).

### Finding timely topics

1. Mission calendars (NASA, ESA, JAXA, ISRO, CNSA, commercial launch providers): launches, flybys, orbit insertions, landings.
2. Sky events: eclipses, oppositions, meteor showers, comets (check visibility for the audience's latitude).
3. New results: press releases from space agencies and observatories, then the underlying paper on arXiv astro-ph / ADS.
4. Rule: a press release is the start; read the paper's abstract and conclusions and note uncertainties before scripting. Launch dates slip: say "scheduled for".

### Research sources

| Source | Good for | Caution |
| --- | --- | --- |
| NASA (science.nasa.gov, mission pages, NSSDCA fact sheets) | Mission facts, planetary fact sheets | Check last-updated date |
| ESA (esa.int, mission pages, ESASky) | European missions, imagery | Imagery licences vary per image |
| JPL Horizons | Ephemerides: positions, distances, orbital elements for any date | Record target, observer, epoch, frame |
| JPL Small-Body Database, Minor Planet Center | Asteroids and comets, close approaches | Orbits get refined; quote the date |
| NASA Exoplanet Archive | Confirmed exoplanets, parameters with uncertainties | Use the parameter set you cite; keep error bars |
| SIMBAD / VizieR (CDS) | Stars and catalogues | Units and epochs |
| arXiv astro-ph, NASA ADS | Papers, citations, refereed status | Preprints are provisional |
| IAU | Names, definitions (planet, dwarf planet), constellations | Naming conventions |
| ESO, NOIRLab, STScI (Hubble/Webb) image releases | High-quality images with captions and credits | Follow each credit line exactly |
| Eyes on the Solar System / Stellarium / Celestia | Checking geometry and viewpoints | Tools for checking, not citations |

Imagery licences: NASA media is generally free to use without implying endorsement (logos and insignia are restricted); ESA, ESO and ESA/Webb images commonly use Creative Commons licences that require credit; check each image page and log it in `review/credits.md`.

### Script structure

| Movement | Share | Content |
| --- | --- | --- |
| Wonder hook | 5-8 % | A striking true image or scale fact; no title card first |
| Orientation | 10-15 % | Where it is, how far, how big, against something familiar |
| Mechanism | 30-35 % | How it works, built step by step with schematics and simulations |
| Evidence | 20-25 % | How we know: instruments, data, the actual images or light curves |
| Open questions | 10-15 % | What is uncertain; competing models stated fairly |
| Return to awe | 5-8 % | Pull back to a larger scale; quiet ending |

### Openers, acts and pacing in this niche

Every film follows docs/ART-DIRECTION.md: the idea is on screen within 3.5 s (never a title card or greeting first), 4-6 acts each with its own camera position and light, a one-sentence visual brief per beat ("The viewer sees [object] do [action] in [place], revealing [idea]"), one main phrase or number per beat, a focus change every 3.5-5 s (Shorts 1-2 s), and burned-in captions in their own band (16:9 y 860-988; 9:16 y 1500-1700).

| Opener | Space example (hypothetical) | Build in |
| --- | --- | --- |
| Scale shock | A football stadium, then the camera pulls out until the stadium is a speck beside a neutron star the size of a city | `scale-comparison-3d-style` |
| Paradox | A planet that should have been swallowed by its star, still orbiting | `astrum-space-cinematic-style` |
| Cold open | The light curve dipping on the night of discovery, then back to why anyone was looking | `astrum-space-cinematic-style` |

- The six movements are the acts; change light at the turn (from sunlit orientation to a dark, single-source evidence act).
- Label false colour, artist's impressions and scaled orbital speeds on screen the first time they appear (counts as the support line).

### Style routing

| Video type | Primary | Combine with |
| --- | --- | --- |
| Planet/moon flybys, black holes, nebulae, missions | `astrum-space-cinematic-style` | `camera-direction-cinematics` for orbits and reveals |
| Sizes, distances, numbers | `scale-comparison-3d-style` | `kinetic-typography-style` for Short versions |
| Playful or kid-friendly explanations, cosmic timelines | `kurzgesagt-style` | `scale-comparison-3d-style` |
| Orbital mechanics, light curves, spectra | `3blue1brown-style` | `visual-capitalist-data-style` for catalogue statistics |
| Spacecraft and rocket internals | `branch-education-cutaway-style` | `apple-keynote-product-style` lighting for hero shots of hardware |
| Mission history and people | `cinematic-documentary-playbook` with `lemmino-noir-style` or `ted-ed-paper-cutout-style` | archival images (licensed) |
| Mission news | `global-news-playbook` rules | `johnny-harris-style` for ground tracks and launch sites |

Default space identity: deep background `#05070D`, nebula blue `#1E3A6B`, star white `#F4F1EA`, warm star `#FFB45E`, data accent `#6FE3D0`, label grey `#9AA3B2`; thin sans labels 28-34 px (16:9) / 36-42 px (9:16) with a 1 px leader line.

### Accuracy and disclosure rules

1. **Image type label**: every non-photographic shot carries a small corner tag: ARTIST'S IMPRESSION, SIMULATION, SCHEMATIC or "NOT TO SCALE". Real images carry credit lines.
2. **Scale disclosure**: if sizes or distances are compressed in the same frame, show "sizes not to scale" or "distances compressed x1000". Prefer true-scale shots when the point is scale.
3. **Colour disclosure**: say when colours are false or mapped from infrared/X-ray; do not present them as what eyes would see.
4. **Numbers**: give uncertainty for measured quantities where it matters (exoplanet masses, ages); round consistently; say "about".
5. **Sound**: if you add sound to space scenes, keep it stylised and consistent; never claim it is real. Sonifications are labelled as data sonification.
6. **Speculation**: life, habitability and "Earth 2.0" claims follow the papers' wording; no hype.
7. **Orbits**: check periods and distances with Horizons or Kepler's third law before animating; animated speeds are scaled and should say so.

## Quality checklist

- [ ] Idea on screen within 3.5 s with one of the openers above; 4-6 acts with their own camera and light; every beat has a visual brief and passes the two-second no-text test; captions clear of focal objects.
- [ ] Every number traced to a database query or paper in the ledger, with epoch/date.
- [ ] Every shot tagged DATA / ARTIST'S IMPRESSION / SIMULATION / SCHEMATIC in the shot list; on-screen tags visible >= 2 s.
- [ ] Scale and colour disclosures present where needed.
- [ ] Image credits match each provider's required wording; logged in `review/credits.md`.
- [ ] Orbital periods, directions of rotation and axial tilts correct (prograde vs retrograde checked).
- [ ] Planet lighting consistent with the Sun's direction in each shot.
- [ ] Labels readable on phone: >= 28 px (16:9), >= 36 px (9:16).
- [ ] Open questions section states competing models fairly.

## Common mistakes

- Asteroid belts drawn as dense rock fields; real ones are mostly empty.
- Planets lit from the camera rather than from the Sun.
- Exoplanet "photos" that are actually artist's impressions, unlabelled.
- Launch dates stated as fixed.
- Mixing light-year and parsec, or km and miles, without saying which.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| True scale makes objects invisible | Use a two-step shot: true scale first (with a pointer), then a labelled "enlarged x N" view. |
| Sources disagree on a value | Use the latest refereed value; mention the range if it changes the story. |
| An image licence is unclear | Do not use it; render a labelled illustration instead. |
| A mission slips after publish | Pinned update with the new date; fix description. |
| Too many numbers in one beat | One headline number per beat; rest to on-screen footnotes or description. |

## Works with

- Strategy and research: `channel-niche-strategy`, `topic-discovery`, `deep-topic-research`, `source-verification`, `story-architecture`.
- Writing and voice: `retention-scriptwriting`, `voiceover-direction`.
- Visuals: `astrum-space-cinematic-style`, `scale-comparison-3d-style`, `kurzgesagt-style`, `3blue1brown-style`, `branch-education-cutaway-style`, `visual-capitalist-data-style`, `camera-direction-cinematics`, `storyboard-shot-planning`, `kinetic-typography-style`.
- Finish: `sound-design-mix`, `video-assembly-render`, `video-quality-review`, `youtube-publishing-kit`.
- Files: `references/data-and-scale.md`, `templates/series-plan.md`, `examples/gravity-assist-video.md`.
