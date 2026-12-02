# 2D Exfoliation Energetics with Anomaly Screening, Kernel & Probabilistic ML

## Overview

This project investigates **two-dimensional (2D) exfoliation energetics** using machine learning methods suited to non-linear physical relationships, outlier/anomaly screening, and uncertainty-aware prediction. Rather than relying solely on a single tree ensemble, this workflow combines anomaly filtering with kernel-based and probabilistic models to examine how physical and compositional descriptors relate to layer exfoliation energetics across 2D materials.

## What This Project Covers

* **Data & Anomaly Screening:** Audits 2D materials descriptors and screens anomalous or extreme entries so unphysical outliers or edge cases do not distort model training or evaluation.
* **Kernel & Probabilistic Modeling:** Evaluates kernel-based and probabilistic machine learning models (alongside baseline comparators) to capture smooth, non-linear physical trends and inspect predictive behavior and uncertainty.
* **Physical & Regime Diagnostics:** Breaks down prediction errors and residuals across material regimes and descriptors to see where estimates are tightest and where structural or bonding complexity creates wider spread.
* **Reproducible Workflow & Visuals:** Keeps preprocessing, validation/test splits, metrics, and diagnostic plots organized and reproducible.

## Key Results & Takeaways

* **Model Performance & Regime Behavior:** Add your holdout / cross-validation metrics (e.g., MAE, RMSE, R², or uncertainty calibration) and note which physical descriptors or material regimes show the strongest agreement vs. largest residuals.
* **Anomaly Screening Impact:** Summarize how many anomalous/extreme entries were flagged or filtered and what that reveals about tail behavior in exfoliation energetics.

## Why It Matters for 2D Materials Research

Exfoliation energetics helps indicate whether layered crystals can be mechanically or liquid-phase exfoliated into 2D monolayers. Pairing anomaly screening with kernel and probabilistic models provides a practical way to flag unusual candidates and assess model uncertainty before running expensive first-principles calculations.
