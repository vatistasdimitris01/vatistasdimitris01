<div align="center">

# vatistasdimitris01

**Full-stack developer · UI designer · builder of web, mobile and AI prototypes**

[Portfolio](https://dvatistas.vercel.app) · [Email](mailto:vatistasdimitris.01@gmail.com) · [Instagram](https://www.instagram.com/vatistasdimitris/) · [X](https://x.com/vatistasdim)

</div>

<p align="center">
  <img src="./contrib-heatmap.svg" width="860" alt="Animated GitHub contribution heatmap" />
</p>

<p align="center">
  <img src="./ascii-portrait.svg" width="370" alt="Animated ASCII portrait" />
  <img src="./info-card.svg" width="490" alt="Terminal-style developer profile card" />
</p>

## About this repository

This is the profile repository for [@vatistasdimitris01](https://github.com/vatistasdimitris01). Its README presents generated SVG profile artwork; the scripts and workflow in this repo refresh the contribution visualization and profile graphics.

## How the profile art is made

- `scripts/fetch_contributions.py` reads the public GitHub contribution calendar for this username, checks that parsed daily totals agree with GitHub’s displayed annual total when available, and writes `data/contributions.json`.
- `scripts/render_heatmap_svg.py` turns that JSON into `contrib-heatmap.svg`, including daily tooltips and summary statistics.
- `scripts/make_ascii_svg.py` converts an image (by default, the public GitHub avatar) into an ASCII-style SVG portrait.
- `scripts/make_info_card.py` renders the terminal-style developer card in `info-card.svg`.
- `.github/workflows/update-profile-art.yml` runs hourly or by manual dispatch and commits refreshed contribution data and heatmap art when they change.

The contribution fetcher reads GitHub’s public contribution page and does not configure an API token. Image generation uses Pillow; network fetching uses Requests and Beautiful Soup.

## Refresh the contribution graph locally

Use Python 3.11 or newer with pip:

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r scripts/requirements.txt
python scripts/fetch_contributions.py
python scripts/render_heatmap_svg.py
```

To produce a static contribution SVG rather than the animated version:

```sh
STATIC=1 python scripts/render_heatmap_svg.py
```

## Regenerate the profile graphics

Install the portrait-generation dependencies and run the scripts from the repository root:

```sh
python -m pip install -r scripts/requirements-portrait.txt
python scripts/make_ascii_svg.py
python scripts/make_info_card.py
```

`make_ascii_svg.py` accepts an optional local image path or image URL, output path and column count:

```sh
python scripts/make_ascii_svg.py --source ./portrait.png --output ./ascii-portrait.svg --columns 72
```

Set `STATIC=1` for a non-animated SVG portrait/card. The profile workflow currently refreshes contribution data and the heatmap only; it does not regenerate the portrait or info card.

## Repository contents

```text
.
├── .github/workflows/update-profile-art.yml
├── data/contributions.json
├── scripts/
│   ├── fetch_contributions.py
│   ├── make_ascii_svg.py
│   ├── make_info_card.py
│   └── render_heatmap_svg.py
├── ascii-portrait.svg
├── contrib-heatmap.svg
└── info-card.svg
```
