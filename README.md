# Oncology Research Writing Tools

A lightweight, browser-based AI assistant for scientific program leaders in translational medicine and oncology research. No backend, no data collection — runs entirely in your browser.

**Live tool → [pchatterjee7.github.io/research-tools](https://pchatterjee7.github.io/research-tools)**

---

## Tools

### Scientific Communication Translator
Translates findings, analysis results, or multi-omics summaries into audience-appropriate communications — calibrated for PIs, grant reviewers, institutional leadership, clinicians, industry partners, or lay audiences. Supports multiple output formats: executive summaries, narrative paragraphs, email bodies, progress report sections, and slide talking points.

### Grant Narrative Drafter
Drafts grant narrative sections in rigorous scientific prose, aligned to NIH/NCI, foundation (PCF, ACS, BCRF), DoD/CDMRP, industry, or internal sponsor conventions. Covers Specific Aims, Significance, Innovation, Approach, Background, Budget Justification, Data Management Plan, Human Subjects/IRB sections, and multi-site coordination plans.

---

## Privacy & API Key

This tool requires an [Anthropic API key](https://console.anthropic.com).

- Your key is stored in **your browser's localStorage only**
- It is sent **directly to `api.anthropic.com`** — this site has no backend and no server logs
- Nothing you enter is stored or transmitted anywhere except Anthropic's API
- You can clear your key at any time from the API Key button

---

## Use locally (no internet hosting needed)

1. Download `index.html`
2. Open it in any modern browser (Chrome, Firefox, Safari)
3. Enter your Anthropic API key via the "API Key" button
4. Use it like a local app

---

## Deploy your own instance

Fork this repo, enable GitHub Pages (Settings → Pages → Deploy from `main` branch, root), and it will be live at `yourusername.github.io/research-tools` within a few minutes.

---

## Built with

- [Anthropic Claude API](https://docs.anthropic.com) — `claude-opus-4-5`
- Vanilla HTML/CSS/JS — zero dependencies, zero build steps

---

## Contributing

Suggestions for additional tools, new audience types, or grant section templates are welcome via Issues or Pull Requests.

---

*Built by [Paramita Chatterjee, Ph.D.](https://pchatterjee7.github.io/Bench2Bytes/) — Scientific Operations Lead, Oncology Data & Strategic Partnerships, Emory University*
