# Extreme Value Theory — Financial Tail Risk

Statistical modelling of extreme financial events using Extreme Value Theory (EVT), implemented in R as part of the ESILV Financial Engineering curriculum (2024).

## Overview

This project applies EVT to quantify tail risks in financial return distributions — events that classical Gaussian models systematically underestimate.

### Methods Implemented

| Method | Description |
|--------|-------------|
| **GEV (Block Maxima)** | Generalized Extreme Value distribution fitted to block maxima of returns |
| **GPD (Peaks-Over-Threshold)** | Generalized Pareto Distribution for exceedances above a high threshold |
| **EVT-VaR / ES** | Value-at-Risk and Expected Shortfall estimated from fitted tail distributions |
| **Return level plots** | Probability of exceeding extreme loss levels over various horizons |

### Asset

BTC/USD daily returns — chosen for its pronounced fat tails and historically extreme drawdowns, making it an ideal stress-test for EVT methods.

## Files

- `Projet_EVT.Rmd` — Full R Markdown source: data processing, EVT estimation, diagnostics, charts
- `Projet_EVT--1-.html` — Rendered report with all outputs and visualizations
- `Rapport_Projet.pdf` — Final written report

## Stack

| Tool | Purpose |
|------|---------|
| R | Core language |
| `evd` / `evir` / `ismev` | EVT-specific packages (GEV, GPD fitting) |
| `ggplot2` | Visualization |
| R Markdown | Reproducible reporting |

## Context

ESILV — Master of Financial Engineering, Market Risk module (Mar. 2024)
