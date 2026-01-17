# Multi-Route Aircraft Trajectory Prediction Using Temporal Fusion Transformers

This repository contains the software materials associated with the paper:

**J. Silvestre, P. Mielgo, A. Bregon, M. A. Martínez-Prieto, P. C. Álvarez-Esteban**  
*Multi-Route Aircraft Trajectory Prediction Using Temporal Fusion Transformers*  
IEEE Access, vol. 12, 2024.  
10.1109/ACCESS.2024.3415419

---

## Abstract

This work addresses the problem of long-term aircraft trajectory prediction in complex air traffic management scenarios. We propose a data-driven approach based on Temporal Fusion Transformers (TFT) to predict the next 150 seconds of flight at any point in the trajectory, using ADS-B surveillance data. The approach is evaluated on multi-route traffic arriving at Madrid-Barajas Airport and compared with LSTM-based architectures, showing competitive and state-of-the-art results in 2D positioning accuracy.

---

## Overview of the Approach

Flight trajectories are modeled as multivariate time series and predicted using a **multi-input multi-output (MIMO)** strategy. Two deep learning architectures are evaluated:

- LSTM-based networks (baseline),
- Temporal Fusion Transformers (TFT).

The approach supports:
- multi-route prediction,
- long-term forecasting,
- full-trajectory analysis.

![Dataset and training workflow](docs/figures/data_workflow_complete.svg)

---

## Architectures

### LSTM-Based Models
A sequence-to-sequence LSTM architecture is used to predict the next 10 timesteps (150 seconds). An additional variant includes fully connected layers for trajectory smoothing.

### Temporal Fusion Transformer
TFT combines LSTM layers with multi-head attention mechanisms, enabling better handling of contextual and temporal dependencies.

---

## Main Results

### Global Performance (Complete Dataset)

TFT achieves competitive performance in multi-route trajectory prediction, particularly in latitude and longitude accuracy.

![MAE and RMSE comparison](docs/figures/mae_rmse_comparison.png)

### Error Analysis Across Prediction Horizon

Prediction errors increase gradually with the forecasting horizon, especially for altitude, while remaining stable for 2D positioning.

<figure>
<img src="docs/figures/error_horizon_distribution.png" width="600px" alt="At-time MAE">
<figcaption>Mean absolute error distribution among the predicted positions (TFT model). Units in degrees (latitude and longitude), and feet.</figcaption>
</figure>

### Performance in Terminal Maneuvering Area (TMA)

When restricted to the airport TMA, TFT outperforms LSTM-based models in 2D positioning accuracy.

![Airport TMA results](docs/figures/airport_tma_results.png)
---

## Repository Structure

- `src/`: Core implementation (data processing, models, training, evaluation).
- `notebooks/`: Reproducibility and analysis notebooks aligned with the paper.
- `docs/`: Figures and extended documentation.
- `requirements.txt`: Python dependencies.

A detailed description is provided in `docs/repository_structure.md`.

---

## Data Availability and Licensing

Due to licensing restrictions, **datasets and trained models are not included** in this repository.

The experiments use:
- OpenSky ADS-B surveillance data,
- EUROCONTROL Network Manager flight plan data.

---

## Usage

This repository is intended to:
- document the methodology proposed in the paper,
- support reproducibility for researchers with access to equivalent data,
- serve as a reference implementation for multi-route trajectory prediction.

Typical workflow:
1. Construct and clean trajectories.
2. Apply windowing and MIMO strategy.
3. Train LSTM or TFT models.
4. Evaluate results on Complete and Airport datasets.

---

## Citation

```bibtex
@article{Silvestre2024TFTTrajectory,
  title   = {Multi-Route Aircraft Trajectory Prediction Using Temporal Fusion Transformers},
  author  = {Silvestre, Jorge and Mielgo, Paula and Bregon, Anibal and Martínez-Prieto, Miguel A. and Álvarez-Esteban, Pedro C.},
  journal = {IEEE Access},
  year    = {2024},
  volume  = {12},
  doi     = {10.1109/ACCESS.2024.3415419}
}
```

