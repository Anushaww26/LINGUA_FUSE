# LINGUAFUSE project website

A static, responsive research-project website inspired by the presentation style of the [NVlabs Neuralangelo repository](https://github.com/nvlabs/neuralangelo). It includes a custom SVG architecture diagram, interactive stage-by-stage model walkthrough, methodology, codebase map, and results transcribed from the supplied project archive.

## Preview locally

Open `index.html` in a browser. No build step or JavaScript framework is required.

## Publish with GitHub Pages

1. Create or open the GitHub repository for LINGUAFUSE.
2. Copy `index.html`, `styles.css`, `script.js`, and the `assets/` directory into the repository root (or copy the complete website folder contents).
3. Commit and push.
4. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. GitHub Pages will publish the site at `https://<username>.github.io/<repository>/`.

## Important project-specific notes

- The architecture was traced from `ser/model.py`, `ser/data.py`, `ser/losses.py`, `ser/train.py`, and `ser/evaluate.py` in the supplied `LINGUAFUSE.zip`.
- The supplied manifest contains 5,531 rows and four labels: `ang`, `hap`, `neu`, `sad`.
- The five-fold summary displayed on the page is from `logs/full_main.log`: multimodal WA 76.65 ± 2.08, UA 77.40 ± 2.80, WF1 76.43 ± 2.33; audio-only inference WA 71.24 ± 5.09, UA 71.71 ± 6.30, WF1 70.83 ± 5.74.
- The uploaded ZIP did not include `configs/default.yaml`, checkpoints, prediction files, or full ablation result tables. Exact backbone checkpoint identifiers and configuration values are therefore not asserted.
- Replace the placeholder GitHub repository link in the header when the repository URL is known.

## Website files

- `index.html` — page content and architecture SVG
- `styles.css` — responsive visual styling
- `script.js` — interactive architecture walkthrough
