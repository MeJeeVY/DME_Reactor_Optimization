# DME Reactor Optimization Platform

A structured computational research framework for:
- Aspen-based simulation
- Latin Hypercube Sampling
- Surrogate modeling
- Multi-objective optimization
- Energy analysis
- Sensitivity studies

## Architecture

Simulation → Raw Data → Metrics → Analysis → Modeling → Optimization

## Structure

- 00_config → variable control
- 01_simulation_engine → Aspen interface
- 02_raw_data → raw simulation output
- 03_processed_data → computed metrics
- 04_analysis → scientific interpretation
- 05_models → ML and optimization
- 06_figures → publication-ready plots
- 07_logs → run tracking

Designed for scalability and thesis-grade reproducibility.
