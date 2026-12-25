
# Serial Dependence in Orientation Perception

### A Simulation-Based Computational Investigation

**Author:** Marjan Makhsous

## Overview

This project explores the computational and statistical
principles of serial dependence in orientation perception,
inspired by Fischer and Whitney (2014).

The objective is to develop a simulation-based analysis
pipeline for understanding how recent stimulus history
influences behavioral responses.

## Methodology

- Simulation of 1,000 orientation trials
- Circular orientation differences
- Derivative-of-Gaussian (DoG) modeling
- Behavioral response simulation with Gaussian noise
- Nonlinear least squares fitting
- Parameter recovery
- Residual analysis
- Bootstrap confidence intervals
- Permutation testing
- Model stability assessment
- Sensitivity analysis

## Key Results

| Parameter | Result |
|---|---|
| True amplitude | 8.19 degrees |
| Estimated amplitude | 8.23 degrees |
| True peak location | 27.78 degrees |
| Estimated peak location | 27.77 degrees |
| RMSE | 4.97 degrees |
| Bootstrap 95% CI | [7.71, 8.82] degrees |
| Bounded permutation p-value | 0.000999 |

Parameter recovery was successful in the simulated
dataset. Numerical instability in the initial permutation
analysis was investigated using parameter constraints
and sensitivity analysis.

## Repository Contents

- [01_data_simulation.ipynb](01_data_simulation.ipynb):
  Simulation, model fitting, statistical analysis,
  visualizations, and scientific interpretation.

## Tools and Libraries

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

## How to Run

Open the notebook in Jupyter Notebook or Visual Studio
Code with the required Python libraries installed.

Run all cells sequentially from top to bottom.

## Limitations

This project uses simulated rather than empirical
behavioral data. The same model was used for data
generation and parameter estimation.

Parameter bounds were introduced after identifying
numerical instability. The statistical analysis is
therefore exploratory.

This project is not a direct replication of the
original study.

## Future Directions

- Analysis of empirical behavioral data
- Comparison of alternative computational models
- Investigation of the relationship between serial
  dependence and statistical learning

## Reference

Fischer, J., & Whitney, D. (2014).
Serial dependence in visual perception.
Nature Neuroscience, 17, 738–743.

https://doi.org/10.1038/nn.3689
