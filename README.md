# Online Anomaly Detection with Gaussian Processes

Real-time failure detection for scientific facilities: a Gaussian process separates long-term drift from short-term
variation, and every new measurement is mapped into a 2D diagram that flags it as normal or anomalous.

[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![GPy](https://img.shields.io/badge/GPy-1.13-orange.svg)](https://github.com/SheffieldML/GPy)
[![License](https://img.shields.io/badge/license-Apache%202.0-green.svg)](LICENSE)

## Overview

We propose a method to detect failures in a series of data points in real time. We fit a Gaussian process (GP) to
monitor short-term variations and long-term trends (such as undesired drift) in sequential noisy observations. Using
the fitted GP, we then map each data point into a graphical visualization that makes it easy to analyze and classify
the point as normal or anomalous. The method was developed on a toy model and applied to experimental data from the
Linac Coherent Light Source (LCLS) at SLAC. Real-time failure detection is crucial for stable operations: it helps
reduce downtime and enables automated control.

![Failure detection on LCLS X-ray pulse energy](assets/lcls_failure_detection_example.png)

*Example on LCLS X-ray pulse energy data. Left: measurements with the long-term trend (red) and short-term variation
(blue). Right: each point mapped by its variation around the trend and its rate of change; points a-d are marked in
both panels.*

> This repository contains the toy-model demonstration only. The LCLS data shown above is not included.

## How it works

- **Online refit.** For each new point, a GP with three additive kernels (long-term + short-term + white noise) is
  fit to all points seen so far with [GPy](https://github.com/SheffieldML/GPy) (L-BFGS plus random restarts, with
  bounded length scales: 1-5 for the short kernel, 15-50 for the long kernel).
- **Decomposition.** The optimized kernels are split into a long-term model (long + noise) and a short-term model
  (short only).
- **Two features per point.** *Variation around the trend* is the long-term model's prediction at the newest point;
  *rate of change* is the analytic derivative of the short-term GP there, with its uncertainty.
- **Classification diagram.** Plotting the two features against each other places each point in a quadrant: points
  inside the grey central region are normal, points outside it are flagged as drift or pattern changes.
- **Kernels.** RBF, Rational Quadratic, Matern 3/2, and a Matern 3/2 (short) + Rational Quadratic (long) combination.

## Installation

```bash
git clone https://github.com/adkoo/AnomalyDetection.git
cd AnomalyDetection
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

GPy 1.13 needs `numpy<2` and `scipy<=1.12`; these pins are already in `requirements.txt`. Tested with Python 3.12.

## Quick start

Open the notebook interactively (the plots update live as each point arrives):

```bash
jupyter notebook Toy_anomaly_drift_and_pattern_change.ipynb
```

Or run it end to end from the command line:

```bash
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=3600 \
    Toy_anomaly_drift_and_pattern_change.ipynb
```

The notebook refits the GP at every point for three kernels on two datasets, which takes about 15 minutes on a recent laptop.
Figures are written to `plots/`. Set `SAVE_RESULTS = True` in the setup cell to also pickle each scan to
`results/pattern_change/`.

## Repository contents

| Path | Description |
| --- | --- |
| `Toy_anomaly_drift_and_pattern_change.ipynb` | Toy signal (sine wave with slow drift and two bursts of a faster oscillation), the online GP fit, GP derivative, and classification diagram, run on anomalous and normal data |
| `assets/` | README figure (LCLS example) |
| `requirements.txt` | Pinned Python dependencies |

## Acknowledgments

Developed by Adi Hanuka in collaboration with Yue Wang and Ricardo Andrade-Pacheco.

## License

Released under the [Apache License 2.0](LICENSE).
