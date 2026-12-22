# Space & Astronomy Playbook

> Niche system for space channels: accurate data sources, scale, orbital mechanics, cinematic 3D routing.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Niche playbooks). Version 1.3.0.

Niche playbook for space and astronomy YouTube channels, documentaries and Shorts: positioning, audience levels, content pillars, evergreen and mission-calendar topic ideas, authoritative data sources (NASA, ESA, JPL Horizons, NASA Exoplanet Archive, Minor Planet Center, SIMBAD, arXiv astro-ph, ADS), image licensing, scale and colour disclosure rules (artist's impression vs real data, false colour, exaggerated scale), orbital mechanics sanity checks, and routing to cinematic 3D, scale-comparison and flat-science styles. Use when the user says "space video", "astronomy channel", "like Astrum", "black hole explainer", "planet flyby", "how big is the universe", "exoplanet video", "mission explainer", "rocket launch explainer", "cosmic scale". It composes sibling skills; it does not draw scenes itself.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/space-astronomy-playbook.git ~/.claude/skills/space-astronomy-playbook
```

Project-only install: clone into `<your-project>/.claude/skills/space-astronomy-playbook` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `space-astronomy-playbook` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the space-astronomy-playbook skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  gravity-assist-video.md
references/
  data-and-scale.md
templates/
  series-plan.md
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Original skill. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
