# climAncash

## Overview
This repository contains the scripts used to perform quality control
and homogenization of meteorological time series.

## Variables
- Precipitation (hourly)
- Air temperature
- Relative humidity
- Wind speed
- Wind direction
- Atmospheric pressure

## Quality Control Approach
- Physical limits
- Temporal consistency
- Persistence tests
- Statistical coherence (μ ± 3σ)
- Hierarchical flag system (M > D > C)

## Repository Structure
- data/: raw and processed meteorological data
- code/: quality control algorithms
- results/: QC flags and summary statistics
- environment/: reproducible computational environment

## Reproducibility
Python 3.11  
pandas 1.5.0  
numpy 1.23.0  

## Version Control
Only code, configuration and documentation are versioned.
Raw data are excluded.