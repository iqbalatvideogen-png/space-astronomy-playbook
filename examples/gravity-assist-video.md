# Worked example: "How a gravity assist works" (Curious Sky archetype, S1)

## User request

> Make a 9-minute video on gravity assists: how spacecraft "steal" speed from planets. Cinematic but clear. Also a Short.

## Questions asked once

Real mission imagery or fully rendered? Voice? Assumed: fully rendered plus two licensed agency images, ElevenLabs v3, both aspects.

## Research ledger excerpt

| Claim | Source | Checked by | Note |
| --- | --- | --- | --- |
| In the planet's frame, the spacecraft leaves with the same speed it arrived | Standard orbital mechanics textbook (record edition, section) | Worked vector diagram | Key insight beat |
| In the Sun's frame, speed can increase; the planet loses a negligible amount of orbital energy | Same textbook; agency educational page | Momentum estimate in `research/checks/` | Show the "negligible" number as an order of magnitude only |
| Example mission flyby dates and distances | JPL Horizons query + mission page | Horizons export saved in `research/data/` | Use "about" and give the date of the data |

## Outline (9:00)

| Beat | Movement | Time | Visual | Tag | Style |
| --- | --- | --- | --- | --- | --- |
| [B01] | Wonder hook | 0:00-0:30 | Probe swings past a giant planet and leaves faster | SIMULATION | `astrum-space-cinematic-style` |
| [B02] | Orientation | 0:30-1:40 | Why rockets cannot carry enough fuel to reach the outer planets directly; rocket-equation bar | SCHEMATIC | `3blue1brown-style` |
| [B03] | Mechanism | 1:40-4:30 | Ball bouncing off a moving train (analogy), then vectors in planet frame vs Sun frame | SCHEMATIC | `3blue1brown-style` |
| [B04] | Mechanism | 4:30-5:30 | Same flyby rendered in 3D, two cameras: planet-fixed and Sun-fixed, split screen | SIMULATION, "speeds scaled" | `astrum-space-cinematic-style` |
| [B05] | Evidence | 5:30-7:10 | Real mission trajectory from Horizons data, labelled dates; one licensed agency image | DATA + credit | `astrum-space-cinematic-style` + `visual-capitalist-data-style` |
| [B06] | Open questions | 7:10-8:20 | Flyby anomaly: small unexplained velocity differences once reported, current explanations stated fairly with sources | SCHEMATIC | editorial cards |
| [B07] | Return to awe | 8:20-9:00 | Pull back to the whole solar system path | SIMULATION, "not to scale" | `scale-comparison-3d-style` |

## Short (45 s)

0-3 s "This planet just threw a spacecraft." -> train-and-ball analogy 3-25 s -> vector reveal 25-40 s -> "and the planet slowed down by almost nothing" 40-45 s with an order-of-magnitude caption.

## Disclosures planned

"Speeds and sizes not to scale" on B04 and B07; credit lines on the agency images; no spacecraft sound effects in vacuum, music only.
