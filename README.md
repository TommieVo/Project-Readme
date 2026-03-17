# Virgil

> *"He knows the terrain. He walks you through it."*

Virgil is a Reddit community intelligence tool that doesn't analyze communities from the outside — it adopts the psychological voice of the community itself, producing intelligence briefs written as the most credible insider that community would produce.

Built for a non-technical founder as a practical alternative to hiring a marketing consultant. If it's good enough to use yourself, it has value to others too.

---

## What it does

Point Virgil at any subreddit and it returns a structured intelligence brief — not a data dump, not a sentiment score, but a portrait of who lives there, what they believe, what they fight about, and how to earn credibility with them.

**Base brief** (new community):
- Psychographic segmentation
- Community ethos & canon
- Fault lines & cultural tensions
- The initiation map
- Commercial intelligence

**Lane report** (flair deep-dive):
- Landscape of that content lane
- What has the most impact
- What to look out for
- What has the most value — and why

All output is written in Virgil's voice: the most credible insider that specific community produces. No analyst tone. No LLM tells.

---

## How it works

```
virgil/
├── fetch.py      # data collection — Reddit JSON API, two-tier scrape
├── virgil.py     # analysis + AI layer — Claude Sonnet, persona prompting
├── data/         # cached Reddit JSON (raw)
└── briefs/       # cached AI briefs (completed output)
```

**Two-tier scrape system:**

- **Base scrape** — top 15 posts all-time, shallow comment threading (10 L1 / 5 L2). Generates a full community portrait. Cached so Reddit is only hit once per community.
- **Flair scrape** — top posts within a specific content lane, deep threading (10 L1 / 5 L2 / 3 L3 / 3 L4). Generates a focused lane intelligence report. Cached separately per flair.

**AI engine:** Claude Sonnet 4.6 via Anthropic API. Persona prompting is the core unlock — the model is instructed to narrate as the community, not describe it.

---

## Tech stack

- Python 3.14
- `praw` · `requests` · `python-dotenv` · `anthropic`
- Reddit public JSON API (OAuth integration in progress)
- Local JSON caching

---

## Getting started

**Prerequisites:** Python 3.10+, an Anthropic API key, a Reddit account

```bash
git clone https://github.com/yourusername/virgil.git
cd virgil
python -m venv venv
venv\Scripts\activate        # Windows
pip install praw requests python-dotenv anthropic
```

Create a `.env` file in the root:

```
ANTHROPIC_API_KEY=your_key_here
REDDIT_CLIENT_ID=your_id        # optional — needed for flair discovery
REDDIT_CLIENT_SECRET=your_secret
```

Run:

```bash
python virgil.py
```

---

## Menu

```
1. New Community    — base scrape + full brief
2. Dive Deeper      — flair discovery + lane report
3. Review saved     — load existing brief
4. Exit
```

---

## Brief library

9 communities profiled so far:

`r/vietnam` · `r/veteransbenefits` · `r/hotsauce` · `r/coffee` · `r/espresso` · `r/ducati` · `r/biohackers` · `r/foreignservice` · `r/photography`

---

## Roadmap

| Stage | Status | Description |
|-------|--------|-------------|
| 1 — Foundation | ✅ Done | Scraping, caching, brief generation, persona prompt, menu |
| 2 — Intelligence quality | 🔄 In progress | Flair scraping, deep threading, controversial posts |
| 3 — Data expansion | ⬜ Planned | Versioning, X.com layer, multi-platform |
| 4 — Conversational layer | ⬜ Planned | Persistent community expert, Q&A mode |
| 5 — UI | ⬜ Planned | Built last, around proven usage patterns |

---

## Design principles

- **Substance before voice** — data depth before conversational layer
- **Community-as-narrator, not analyst-describing-community** — the persona approach is the core unlock
- **UI built last** — around proven usage patterns, not assumed ones
- **Think before building** — conceptual alignment before implementation

---

## Cost

Roughly $0.15–$0.22 per base community run at current Anthropic pricing (Claude Sonnet 4.6, 9,500 token limit).

---

## Origin

Built initially as a marketing intelligence tool for [New Saigon Trading Company](https://), a Vietnamese premium commodity import business. The insight: rather than pay a consultant to understand a community, build the tool yourself.

---

## License

MIT
