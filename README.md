# StepJEPA project page

A static page: `index.html` plus the `assets/` folder. There is no build step and
nothing loads from another site (fonts, video and figures are all in `assets/`).

## Where it lives

This folder is the `gh-pages` branch of `afz225/stepjepa`, with `index.html` at the
top level. The code stays on `main`; nothing here depends on it.

In the repository on GitHub, Settings, then Pages, should say "Deploy from a
branch", `gh-pages`, `/ (root)`. The page is served at
`https://afz225.github.io/stepjepa/`.

The empty `.nojekyll` file tells GitHub to serve the files as they are. Keep it.

## Link previews

X, LinkedIn and Slack build the preview card from three tags near the top of
`index.html` (`canonical`, `og:url`, `og:image`). They are set to
`https://afz225.github.io/stepjepa`. If the address ever changes, change all three.
The preview image is `assets/img/share.jpg` (1200 x 630).

## Before you share the link

- The "Read the paper" and "PDF" buttons point at arXiv:2611.40377. They show
  whichever version is current there.
- "Discuss on Hugging Face" points at `huggingface.co/papers/2611.40377`. Open it
  once yourself first so the page exists.
- The code status is plain text. When the release is approved, replace this line

      <li><span class="pending">Code: awaiting institutional approval</span></li>

  with

      <li><a class="btn" href="https://github.com/afz225/stepjepa">Code</a></li>

## Changing things

- Video: replace `assets/video/stepjepa.mp4` and `assets/img/poster.jpg` (the
  frame shown before it plays).
- Method figure: replace `assets/img/method.png`.
- Numbers: every number is written directly in `index.html`. The table, the
  ablation bars and the chart are plain HTML and SVG; the depth switcher reads
  its accuracies from the small `D = {...}` block in the script at the bottom.
- To preview locally, run `python3 -m http.server` in this folder and open
  `http://localhost:8000`.

## Fonts

STIX Two Text, subset, under the SIL Open Font License. See `assets/fonts/NOTICE.txt`.
