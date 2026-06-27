# Portfolio Optimization — Markowitz Mean-Variance Analysis

An interactive simulation of **Markowitz Modern Portfolio Theory (MPT)**, exploring how to balance risk and return across multi-asset portfolios. Built as a Financial Mathematics group project.

## Overview

This project implements the Markowitz mean-variance framework to construct and visualize the **efficient frontier** — the set of optimal portfolios that offer the highest expected return for a given level of risk.

Two scenarios are covered:

- **2-Asset Portfolio** — one slider controls the allocation between a low-risk and a high-risk asset
- **3-Asset Portfolio** — two sliders control allocations across three asset classes (bonds, balanced fund, equities); the third weight is inferred automatically

## Features

- Interactive sliders (via `ipywidgets`) to explore different portfolio compositions in real time
- Plots of **Expected Return vs. Variance** and **Expected Return vs. Standard Deviation (Risk)**
- 3D weight-distribution visualization for the three-asset case
- Live readout of portfolio statistics: expected return, variance, standard deviation, and Sharpe ratio

## Files

| File | Description |
|---|---|
| `simulation.ipynb` | Main Jupyter notebook with all simulations |
| `Optimizing Risk and Return.pdf` | Project report |
| `Optimizing Risk and Return Simulation.pdf` | Simulation results and analysis |
| `Optimizing Risk and Return.pptx` | Presentation slides |
| `Markowitz.pdf` | Reference material on Markowitz theory |

## Getting Started

### Prerequisites

```
Python 3.8+
jupyter
numpy
matplotlib
ipywidgets
```

### Installation

```bash
pip install numpy matplotlib ipywidgets jupyter
jupyter nbextension enable --py widgetsnbextension
```

### Running the Notebook

```bash
jupyter notebook simulation.ipynb
```

Use the sliders in each section to explore how changing portfolio weights shifts the position along the efficient frontier.

## Theory

For a portfolio of $n$ assets with weight vector $\mathbf{w}$, expected return vector $\boldsymbol{\mu}$, and covariance matrix $\boldsymbol{\Sigma}$:

$$E_p = \mathbf{w}^\top \boldsymbol{\mu}, \qquad \sigma_p^2 = \mathbf{w}^\top \boldsymbol{\Sigma}\, \mathbf{w}$$

The efficient frontier traces the minimum-variance portfolios for each achievable return level.

## License

For academic use only.
