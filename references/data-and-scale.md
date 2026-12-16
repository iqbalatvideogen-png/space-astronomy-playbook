# Space Data, Scale and Sanity Checks

## 1. Recording a data query (ledger format)

| Field | Example of what to record |
| --- | --- |
| Database | JPL Horizons / NASA Exoplanet Archive / SBDB / SIMBAD |
| Query | target, observer location (geocentric, heliocentric, site), time span, step |
| Frame / epoch | e.g. ecliptic J2000, TDB |
| Retrieved | date and time |
| Value used | number + unit + uncertainty |
| Rounding on screen | "about 778 million km" |

Save raw exports under `research/data/` so numbers can be re-derived.

## 2. Quick sanity checks before animating

- Kepler's third law (Sun-centred, P in years, a in AU): P^2 ~ a^3. Earth a = 1, P = 1. If your animated orbit disagrees by more than a few percent (for planets), recheck.
- Circular orbital speed v = sqrt(GM/r). Low Earth orbit is about 7.7 km/s at 400 km altitude; a value far off signals a unit error.
- Light travel time: 1 AU is about 8.3 light-minutes. Distances in light-time are a good intuitive companion number.
- Angular size: theta (radians) ~ diameter / distance. The Moon and Sun are both about 0.5 degrees from Earth; useful to check eclipse shots.
- Rotation direction: most planets rotate prograde; Venus and Uranus are the classic exceptions (check the specific object).
- Tilt: check axial tilt for each planet before rendering seasons or rings.

## 3. Scale strategies

| Goal | Strategy | Disclosure |
| --- | --- | --- |
| Show sizes | Side-by-side spheres at true relative diameter | none needed if true |
| Show distances | True-scale line with a moving dot; time-lapse travel at light speed | "travel sped up x N" |
| Both at once | Impossible legibly at true scale; split into two shots | "sizes not to scale" if combined |
| Huge ranges (atom to galaxy) | Powers-of-ten zoom with a scale bar showing current width | scale bar always visible |
| Numbers too big | Anchor chain: football -> city -> Earth -> Sun; one step per beat | none |

Scale bar spec: bottom-left inside safe area, 2 px line, end ticks 12 px, label 26 px (16:9) / 34 px (9:16), value updated every frame with SI prefix.

## 4. Colour and imagery types

| Type | What it is | Tag |
| --- | --- | --- |
| True colour photo | Combined from red/green/blue filtered images approximating eye response | credit only |
| Enhanced colour | Contrast or saturation stretched | "enhanced colour" |
| False/representative colour | Non-visible bands mapped to colours (infrared, X-ray, radio) | "false colour: <bands>" |
| Simulation | Output of a physical model | SIMULATION |
| Artist's impression | Illustration informed by data | ARTIST'S IMPRESSION |
| Schematic | Simplified diagram | SCHEMATIC or none if obvious |

Tag spec: top-right corner inside safe area, 22-24 px caps, `#9AA3B2` at 80 % opacity, 1.0 s fade-in.

## 5. Image credit handling

1. Open the image's own release page; copy the credit string exactly.
2. Note the licence (public domain / CC BY 4.0 / CC BY-SA 3.0 IGO / custom).
3. Never imply agency endorsement; do not use agency logos as branding.
4. Store originals in `assets/` and log in `review/credits.md` with URL and access date.

## 6. Mission and launch timing language

- "scheduled for" (not yet happened), "launched on" (verified), "expected to arrive in" (plan), "arrived" (confirmed by the agency).
- Record the source and time for every date; re-check 24 h before publish.
