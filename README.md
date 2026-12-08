# PlanetX NASA26

<p align="center">
  <img src="docs/deliverables/03-screenshots/01-home.png" alt="PlanetX NASA26 landing page: spot the movers in the sky" width="48%">
  &nbsp;
  <img src="docs/deliverables/03-screenshots/03-epsilon-indi-b-detection.png" alt="Epsilon Indi B difference image with the detected high-proper-motion object marked" width="48%">
</p>
<p align="center">
  <img src="docs/deliverables/03-screenshots/02-wise-0855-frame.png" alt="SPHEREx D6 survey-pass coadd of WISE 0855, real data" width="48%">
  &nbsp;
  <img src="docs/deliverables/03-screenshots/04-barnards-star-frame.png" alt="SPHEREx D2 survey-pass coadd of Barnard's Star, real data" width="48%">
</p>
<p align="center">
  <img src="docs/deliverables/03-screenshots/06-explore.png" alt="Explore page with the five challenge targets and the SPHEREx gallery" width="48%">
  &nbsp;
  <img src="docs/deliverables/03-screenshots/07-museum.png" alt="Museum halls explaining the science behind the project" width="48%">
</p>

Public web tool to blink SPHEREx sky images over time, so anyone can spot moving and variable objects. Built for the 2026 NASA Space Apps Challenge "Planet X and SPHEREx". Planet X is the motivation: this tool makes no discovery claims.

**Live demo:** https://huggingface.co/spaces/elsayedelmandoh/planetx-nasa26

**Direct app:** https://elsayedelmandoh-planetx-nasa26.static.hf.space

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Setup](#setup)
  - [0. Prerequisites](#0-prerequisites)
  - [1. Clone the Repository](#1-clone-the-repository)
  - [2. Create the Environment](#2-create-the-environment)
  - [3. Environment Variables](#3-environment-variables)
- [Usage](#usage)
- [Repository Map](#repository-map)
- [Benchmark Targets](#benchmark-targets)
- [Data Credit](#data-credit)
- [Contributing](#contributing)
- [Author](#author)

## Overview

**Hook / problem.** NASA's SPHEREx mission maps the whole sky every six months in 102 near-infrared bands and returns images of more than a billion objects. Comets, asteroids, brown dwarfs, and variable stars reveal themselves by shifting position or brightness between epochs, but no single person can sift through that volume alone. The only route today is to pull FITS files from IRSA by hand and blink them in a local viewer.

**Goal.** A public web tool where anyone types a right ascension and declination, picks a field of view, and watches that patch of sky blink through the SPHEREx epochs, so a moving or variable object is obvious in seconds instead of hours.

**Solution / aha moment.** An offline Python pipeline pulls real SPHEREx DR1 and QR3 Level 2 visits from NASA/IPAC IRSA (SIA v2) and cuts 7.5 arcmin cutouts centred on each target's proper-motion-propagated position (Gaia DR3). It masks bad pixels from the flags extension, reprojects to one north-up grid, and median-stacks each survey pass. It then makes background-subtracted difference images between passes and runs a rule-based detector with a Gaia DR3 cross-match plus an ML real-bogus classifier. PNGs and JSON land in `web/cache/`, and a static site (Youssef's landing design plus the blink tool) plays them. The aha moment is the shift itself: a dot that was not there a second ago, and the tool saying what it is.

**Results.** Read from `web/cache/index.json`, the pass JSON files and `web/cache/ml_metrics.json`:

| Item | Value |
|---|---:|
| Benchmark targets | 5 |
| Target-detector combinations | 13 |
| Survey-pass coadds | 40 (3 or more per target and detector, 4 for Epsilon Indi B) |
| Difference images | 27 |
| SPHEREx visits stacked | 698 (summed over the pass coadds, a visit in two detectors counts twice) |
| Classifier recall | 0.935 |
| Classifier false positive rate | 0.046 |
| Classifier ROC AUC | 0.992 |
| Classifier n_train / n_test | 864 / 216 |

Headline: Epsilon Indi B (detector 6) is detected as a known high-proper-motion object in every difference frame (`diff-1-2`, `diff-2-3`, `diff-3-4`, peaks at 48, 55 and 37 sigma). This is a recovery of a known object, not a discovery.

Honest limits:

* Static site: no live queries. Only precomputed targets are browsable.
* One detector per target for Epsilon Indi B, RW Aurigae and R Draconis. WISE 0855 and Barnard's Star have more.
* Bright stars saturate. Barnard's Star core is shown as saturated, not measured.
* WISE 0855 motion between passes is below the detection threshold.
* The classifier is trained on injected movers plus real static-star residuals, so its scores rank candidates and are not proof of anything.

## Key Features

* **Coordinate input:** RA and Dec in decimal degrees or sexagesimal (`08h 55m 10.8s`), parsed with Astropy. Shipped.
* **Benchmark target presets:** the five required targets as one-click buttons. Shipped.
* **URL params:** `?ra=...&dec=...&fov=...` plus `det` and `mode`, so any view is shareable. Shipped.
* **Blink player:** cycles the survey-pass coadds, which is where movers pop. Shipped.
* **Survey-pass coadds:** median stack of each pass after bad-pixel masking and reprojection. Shipped.
* **Difference images:** background-subtracted, pass minus pass. Shipped.
* **Expected-motion arrow:** drawn from Gaia DR3 proper motion. Shipped.
* **Rule-based detector + Gaia cross-match:** 5-sigma threshold, dipole pairing, proper-motion match, Gaia DR3 labels. Shipped.
* **ML score:** real-bogus classifier score per detection. Shipped.
* **Saturated-core display:** saturated pixels render white. Shipped.
* **Offline re-render:** rebuild frames from cached cutouts with `--offline`. Shipped.
* **Live queries for any coordinate:** not shipped. The site is static.
* **102-band spectra:** not shipped.
* **Flag overlay:** not shipped.
* **Aladin panel:** not shipped.

## Setup

### 0. Prerequisites

Before running this project, ensure you have the following installed:

* [Git](https://git-scm.com/)
* [uv](https://docs.astral.sh/uv/), or Python 3.12 with pip
* Network access to IRSA for precompute runs, serving and tests need none
* Optionally [Anaconda](https://www.anaconda.com/) or Miniconda if you prefer a Conda environment

### 1. Clone the Repository

```bash
git clone https://github.com/elsayedelmandoh/planetx-nasa26
cd planetx-nasa26
```

### 2. Create the Environment

```bash
# with uv, what the repo and ci use
uv sync

# or with conda
conda create -n planetx-nasa26 python=3.12 -y
conda activate planetx-nasa26
pip install -e . pytest httpx ruff
```

### 3. Environment Variables

Copy the example file and fill it in. `.env` is gitignored, never commit it.

```bash
cp .env.example .env
```

| Variable | Default | What it does |
|---|---|---|
| `ENV` | `development` | Runtime environment label |
| `LOG_LEVEL` | `INFO` | Log verbosity |
| `API_HOST` | `0.0.0.0` | API bind address |
| `API_PORT` | `8000` | API port |
| `INBOUND_API_KEY` | empty | When set, requests must send `x-api-key` |

Values that are not secret, the data release, the FOV presets, and the benchmark targets, live in `configs/default.yaml`. `.env` overrides the YAML when both set the same key.

## Usage

To run the application locally:

```bash
make serve
```

Then open http://localhost:8000/

| Command | What it does |
|---|---|
| `make serve` | Run the FastAPI app with reload on port 8000 |
| `make test` | Run the offline test suite |
| `make eval` | Run the offline eval gate |
| `make lint` | Ruff check plus format check |
| `make format` | Ruff format plus Ruff autofix |

The API answers `GET /health` and `GET /api/targets`. The frontend is served from `web/` at `/`. The live site is a static Hugging Face Space that serves `web/` as is.

Precompute (needs IRSA network access, `--offline` re-renders from cached cutouts):

```bash
uv run python -m src.utils.data_acquisition --target "<name>" --detector dN   # one target and detector
uv run python -m src.utils.data_acquisition --all                              # every target
uv run python -m src.utils.data_acquisition --all --offline                    # re-render only
uv run python -m src.utils.ml_classifier train
uv run python -m src.utils.ml_classifier score
uv run python -m src.evals.runner --gate
```

## Repository Map

| Path | Holds |
|---|---|
| `web/` | Static site: `home.html` (landing), `index.html` (blink tool), `team.html`, `app.js`, `styles.css`, `cache/` (precomputed PNGs, JSON, `index.json`, `ml_metrics.json`) |
| `src/api/` | FastAPI app and routes, serves `web/` at `/` |
| `src/core/` | Settings loader (`configs/*.yaml` + `.env`), logging |
| `src/utils/` | `data_acquisition.py` (IRSA pull, cutouts, passes, cache), `data_processing.py` (masking, reprojection, stacking, difference, detector), `ml_classifier.py` (real-bogus train and score), coordinate parsing |
| `src/evals/` | Offline eval gate: checks the 5 targets each have 3 or more survey passes |
| `configs/` | Values: data release, FOV presets, benchmark targets |
| `data/` | `raw/` downloads, `processed/` cached cutouts, `samples/` small fixtures |
| `evals/` | Benchmark notes and figures |
| `notebooks/` | Exploration: data acquisition, EDA, data processing |
| `tests/` | Unit, integration. Offline by default |
| `docs/project-definition/` | Problem, goal, architecture, API contract, decision log |
| `docs/deliverables/` | Presentation draft (`02-presentation/`), screenshots (`03-screenshots/`) |
| `docs/.internal/` | Agent plans and notes, not product docs |
| `.github/workflows/` | `ci.yml` (lint, test, eval gate) and `deploy.yml` (static Hugging Face Space deploy) |

Every folder holds an `00-quickstart.md` with the details for that folder.

## Benchmark Targets

| Target | RA (deg) | Dec (deg) | Kind | Detector | Survey passes |
|---|---:|---:|---|---|---:|
| WISE 0855 | 133.795129 | -7.245147 | Fast-moving brown dwarf | d1, d2, d4, d5, d6 | 3 each |
| Barnard's Star | 269.452075 | +4.693364 | High proper-motion red dwarf | d1 to d5 | 3 each |
| Epsilon Indi B | 331.044147 | -56.782844 | Binary brown dwarfs | d6 | 4 |
| RW Aurigae | 76.956375 | +30.401389 | Variable star | d2 | 3 |
| R Draconis | 248.167625 | +66.755000 | Variable star | d3 | 3 |

Coordinates live in `configs/default.yaml` and load as preset buttons from `GET /api/targets`. Detectors and passes come from `web/cache/index.json`.

## Data Credit

SPHEREx data: NASA / JPL-Caltech / IPAC via the NASA/IPAC Infrared Science Archive (IRSA).

- SPHEREx DR1 DOI: [10.26131/IRSA678](https://doi.org/10.26131/IRSA678)
- SPHEREx QR3 DOI: [10.26131/IRSA662](https://doi.org/10.26131/IRSA662)

## Contributing

Contributions are welcome! If you'd like to improve this project, please follow these steps:

1. Fork the repository.
2. Create a branch for your feature or bug fix (`git checkout -b feature/my-new-feature`).
3. Keep the repeatable logic in `src/`, not in a notebook, and add one small test for it.
4. Commit your changes with clear messages (`git commit -m 'add some feature'`).
5. Push to your fork (`git push origin feature/my-new-feature`).
6. Make sure `make lint` and `make test` pass.
7. Open a pull request.

## Author

Developed by

* Elsayed Elmandoh - NLP/LLM Engineer - [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
