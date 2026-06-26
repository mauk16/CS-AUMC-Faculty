# AUMC Faculty Page — Redesign

Two standalone HTML files, zero dependencies, zero build step.

## Files
| File | What it is |
|------|-----------|
| `index.html` | Landing page to pick version |
| `v1-enhanced.html` | Version 1 — Enhanced classic design |
| `v2-immersive.html` | Version 2 — 3D immersive scroll experience |
| `vercel.json` | Vercel routing config |

## Deploy to Vercel (recommended — 1 min)
1. Push this folder to a GitHub repo (public or private)
2. Go to [vercel.com](https://vercel.com) → New Project → Import that repo
3. Framework: **Other** → Deploy
4. Done. You get a live URL like `aumc-faculty.vercel.app`

## Deploy offline / local preview
Just open any `.html` file directly in a browser.
Images load from `aumc.edu.pk` so you need internet for photos.

## Customise
- Faculty data is a JS array at the top of each `<script>` tag
- Colors are CSS variables at the top of each `<style>` tag
- To add/remove a faculty member: edit the `FACULTY` array and bump the counts in the filter bar
