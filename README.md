# AETHERION

A single-page site for **AETHERION**, a maritime technology company enhancing the lifecycle safety, sustainability and operational efficiency of ships and offshore structures through digitalisation, advanced maritime technologies and autonomous systems (autonomous inspection and autonomous vessels). Its method is **Digital Healthcare Engineering (DHE)**: continuous monitoring, accurate diagnosis and timely intervention.

The hero loads three.js and the GLB models from CDNs/`models/`, so serve it over HTTP (GitHub Pages, or `python -m http.server`); opened as a local file it falls back to the procedural hull.

The page is **fully self-contained**. `index.html` has all CSS, JavaScript, and the hero image (embedded as a base64 data URI) inlined into the single file, so it works both as a local file you can double-click and as a GitHub Pages site with zero build step.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire site — open it directly in a browser, or deploy as-is. |
| `media/containership-twin.mp4`, `media/containership-twin-720.mp4` | The containership digital twin video (69 s, silent): 1080p, and 720p for small screens. |
| `media/containership-twin-poster.jpg` | Still shown before the video plays. |
| `media/share.jpg` | Social-share (Open Graph) image. |
| `media/mark.webp`, `media/icon.png` | The AETHERION "A" mark for the nav and footer, and the browser icon. |
| `hero-ship-dhe.jpg` | Earlier hero image; no longer used by the page. |
| `models/vessel.glb` | Hero 3D model: autonomous cargo vessel (Higgsfield, Tripo text-to-3D, untextured; restyled in-page as a digital twin). |
| `models/robot.glb` | Autonomous inspection crawler that scans the hull in the hero (Higgsfield; shared with azizsindi.github.io). |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is and skip Jekyll processing. |

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g. `aetherion`).
2. Add these files to the repo root and push:
   ```bash
   git init
   git add .
   git commit -m "AETHERION site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Select branch **`main`** and folder **`/ (root)`**, then **Save**.
6. Wait ~1 minute. Your site will be live at:
   `https://<your-username>.github.io/<your-repo>/`

> For a site at `https://<your-username>.github.io/` (no sub-path), name the repository exactly `<your-username>.github.io`.

## Customising

- **Contact email** — the footer and any contact links use the placeholder `hello@aetherion.example`. Find-and-replace it with your real address.
- **Brand name** — every visible label reads **AETHERION**. If you want a different spelling, find-and-replace `AETHERION` (and the lowercase `aetherion` in the email) across `index.html`.
- **Social-share image URL** — the `og:image` / `twitter:image` meta tags point to `assets/hero-ship-dhe.jpg` as a relative path. Once deployed, for the richest link previews on some platforms you can switch these to the absolute URL, e.g. `https://<your-username>.github.io/<your-repo>/assets/hero-ship-dhe.jpg`.

### Optional: lighter HTML by linking the image externally

The embedded base64 image makes `index.html` large (~300 KB). If you'd rather keep the HTML small, the standalone image is already in `assets/`. Replace the inline data URI with a normal relative `src`:

1. In `index.html`, find the hero `<img>` tag (its `src` starts with `data:image/jpeg;base64,…`).
2. Replace the entire long `src="data:image/jpeg;base64,…"` value with:
   ```html
   src="assets/hero-ship-dhe.jpg"
   ```

The page will look identical; the browser will load the image from the `assets/` folder instead of from inside the HTML. (The trade-off: `index.html` is no longer a single self-contained file.)

## Credit

Built on the Digital Healthcare Engineering framework developed at UCL. Reference material:

- ICSOS 2021 — Sindi, Thomas & Paik: <https://discovery.ucl.ac.uk/id/eprint/10212690>
- Data-Centric Engineering review (2024): <https://doi.org/10.1017/dce.2024.14>
- Researcher profile: <https://profiles.ucl.ac.uk/81227-abdulaziz-faisal-sindi-sindi/about>
