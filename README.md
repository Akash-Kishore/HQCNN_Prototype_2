# HQCNN Prototype 2

An experimental follow-up to the traffic-sign classification project, focused on exploring feature extraction and a compact representation before connecting a quantum-circuit classifier.

## Contents

| Notebook | Purpose |
| --- | --- |
| [setup](Notebooks/setup.ipynb) | Environment and project setup |
| [STN Gabor PIFE](Notebooks/STN_GaborPIFE.ipynb) | Spatial transformation and Gabor-based feature extraction experiments |
| [Classical backbone training](Notebooks/classicalBackboneTraining.ipynb) | Classical feature-extractor development |
| [Bottleneck verification](Notebooks/bottleneckVerification_linearProbeGuardrail.ipynb) | Range, variance, covariance rank and linear-probe diagnostic scaffolding |

## Motivation

A quantum classifier generally accepts a small number of encoded features. This project investigates how to preserve useful image information when compressing a classical feature representation into a small input vector.

## Status and limitations

This is an architectural research prototype, not a completed quantum classifier. The bottleneck verification notebook contains mock modules, simulated sample counts, synthetic features and example accuracy values; these are diagnostic scaffolding, not measured model performance. No trained end-to-end classifier or complete dataset is present here. Use Python, PyTorch and Jupyter, adapt local data paths, and validate against actual held-out data before drawing conclusions.
