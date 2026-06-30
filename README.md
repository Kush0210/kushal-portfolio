# Kushal Shah — Portfolio Site

A static, single-page site (HTML/CSS/JS + Three.js). No build step required.

## Deploy to Vercel
1. Push this folder to a GitHub repo (or drag-and-drop the folder at vercel.com/new).
2. In Vercel, "Import Project" → select the repo → Framework Preset: **Other** (it will auto-detect as static).
3. Deploy. That's it — `index.html` is served at the root automatically.

Alternatively, with the Vercel CLI from inside this folder: `vercel deploy`.

## What to edit before going live

| What | Where in `index.html` | Notes |
|---|---|---|
| LinkedIn URL | Search `Contact` section + nav, `href="#"` next to `in LinkedIn` | Currently a placeholder `#` |
| GitHub URL | Search `href="#"` next to `⌥ GitHub`, also next to "Source ↗" on both project cards and the LTI Mindtree experience entry | All placeholders |
| Live demo link | RAG Chatbot project card, `Live Demo ↗` | Point to your deployed Streamlit app |
| Location | `About` section spec table (`Location` row) and hero meta tag (`📍 Ahmedabad, India`) | I used Ahmedabad based on context — confirm or change |
| "Open to roles" status | Hero subtitle + About spec table | Update or remove once you're placed |
| Certification links | `Certifications` section, three `href="#"` | Add Credly/IBM badge URLs if you have them |
| 4th project card | `+ More on GitHub` ghost card in Projects | Either link it to your GitHub or replace with a real 4th project |
| Profile photo | Not included — the design intentionally uses no photo (HUD/bounding-box motif instead). Add one if you'd like, in the hero `.hud` area |
| Resume file | `resume.pdf` in this folder | Replace with an updated version any time — the filename must stay `resume.pdf` or you need to update the `href="resume.pdf"` links (there are two: nav button + hero button) |

## Notes
- All metrics in the hero/about/experience sections (94% accuracy, 25+ FPS, 30% false-positive reduction, 40% inspection time cut) are pulled directly from your resume — nothing invented there.
- The bounding-box labels in the hero ("COMPUTER_VISION · 0.97" etc.) are decorative/thematic, not real model scores.
- Fonts (Space Grotesk / IBM Plex Sans / IBM Plex Mono) and Three.js load from public CDNs — no API keys needed.
