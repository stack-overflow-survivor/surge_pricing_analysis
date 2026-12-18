---
title: Surge Pricing Impact Analysis
emoji: 🚗
colorFrom: red
colorTo: blue
sdk: gradio
sdk_version: 4.0.0
app_file: app.py
pinned: false
---

# Surge Pricing Analysis

Gradio tool simulating rideshare surge pricing and estimating its effects on riders and drivers.

**Status:** Working prototype | **Stack:** Python, Gradio, Pandas | **Run:** `python app.py` from the nested app folder

[What It Does](#what-it-does) · [Repository Layout Note](#repository-layout-note) · [Quickstart](#quickstart) · [Project Structure](#project-structure)

The app simulates daily ride demand and driver supply, applies a surge multiplier on a chosen share of days, and reports completion rate and wait time for surge days and normal days. Three sliders control the number of days, the multiplier, and the surge frequency.

Demand falls as the multiplier rises and supply rises with it, using fixed response factors in the code. The output is a text summary rather than a chart.

## What It Does

* **Market simulation**: Generates daily demand and supply from normal distributions with a fixed random seed.
* **Surge selection**: Picks surge days at random according to the frequency slider.
* **Rider outcome**: Estimates completion rate from supply divided by demand, capped at one.
* **Wait estimate**: Converts the completion shortfall into a wait time in minutes.
* **Side by side summary**: Reports overall, surge day, and normal day values in one text block.

## Repository Layout Note

The surge pricing app does not sit at the top level of this repo. It lives under `Documents/Claude/Projects/uber/lyft rider project/surge_pricing_analysis/`, together with its own README, requirements file, and Hugging Face frontmatter.

The top level README in the clone describes an unrelated medical report agent, and the top level folders hold clinical documents and sample medical data. This patched README follows the nested surge pricing code instead, so the title, description, and run command match the app that actually exists.

The nested README also names three causal inference methods. The shipped `app.py` does not implement those methods, so this README describes only the simulation that the code performs.

## Quickstart

Move into the nested app folder, install the listed packages, and start Gradio:

```bash
cd "Documents/Claude/Projects/uber/lyft rider project/surge_pricing_analysis"
pip install -r requirements.txt
python app.py
```

The requirements file lists more packages than the app imports. The code itself uses Gradio, Pandas, and NumPy.

## Project Structure

```text
Documents/Claude/Projects/uber/lyft rider project/surge_pricing_analysis/
  app.py            Gradio interface and surge simulation
  README.md         Nested app README with Space frontmatter
  requirements.txt  Python dependencies for the nested app
README.md           Top level README for an unrelated medical report agent
clinical_AI/        Clinical agent documents and sample data
docs/               Clinical agent documents
test-data/          Sample medical report data
LICENSE             License file
```

## Limits And Next Steps

* **Fixed response factors**: Demand and supply responses are constants in the code, not estimates fitted to trip data.
* **No causal methods yet**: Matching, synthetic control, and interrupted time series would need new code and real marketplace data.
* **Layout cleanup**: Moving the nested app to the repo root would let the Space frontmatter point at a real top level `app.py`.

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
