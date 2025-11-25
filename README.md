# Schizophrenia Self--Other Agency Model

Computational Modeling of Efference Copy Failure and Dopaminergic Gain

## Overview

This project models how weakened internal predictions (efference copy)
and elevated dopaminergic gain interact to produce self--other
misattributions. The model simulates how the brain distinguishes
self-generated actions, sensations, and thoughts from external sources,
and how this mechanism breaks down in schizophrenia or manic states.

## Hypothesis

When internal predictions about one's own actions and thoughts are too
weak, the brain cannot reliably decide whether an experience originates
internally or externally. This leads to misattributed sensations or
inner speech. When excessive dopamine is present, these misattributions
gain abnormal significance, intensity, and emotional weight, making them
feel real and externally caused.

## Model Architecture

Three neuronal populations are simulated using Brian2:

-   Motor (M)
-   Sensory (S)
-   Agency Detector (A)

Key mechanisms:

-   **Inhibitory efference copy (M → S inhibitory):** Predictive
    cancellation of expected sensory feedback.
-   **Agency computation (S → A):** Residual signal indicates external
    vs self-generated origin.
-   **Dopaminergic gain:** Amplifies prediction-error-related activity.

## Experiments

### Baseline Simulation

Normal predictive cancellation and normal dopaminergic gain.

### Parameter Sweep

Two-dimensional sweep:

-   Efference Strength: 0.0 → 1.0
-   Dopaminergic Gain: 1.0 → 3.0

Produces heatmaps showing regions where self--other distinction becomes
unstable.

### Stability Analysis

Phase-plane analysis and differential-equation stability (using optional
SageMath) to determine critical points where the system transitions to
pathological dynamics.

## Folder Structure

    schizophrenia_self_other_model/
        notebooks/
            baseline_model.ipynb
            parameter_sweep.ipynb
            ode_stability.ipynb

        models/
            snn_model.py

        results/
            baseline/
            sweeps/
            ode_analysis/

        docs/
            summary.pdf
            references.md

        data/
            eeg/

## Requirements

-   Python 3
-   Brian2
-   NumPy
-   SciPy
-   Matplotlib
-   Pandas
-   MNE-Python
-   SageMath (optional)

Install all Python libraries:

    pip install -r requirements.txt

## How to Run

1.  Clone the repository:

```{=html}
<!-- -->
```
    git clone https://github.com/YOURUSERNAME/schizophrenia-agency-model.git

2.  Open JupyterLab:

```{=html}
<!-- -->
```
    jupyter lab

3.  Run the notebooks in order:

-   baseline_model.ipynb
-   parameter_sweep.ipynb
-   ode_stability.ipynb

## Results Summary

-   Strong efference copy + normal dopamine = stable sense of agency.
-   Weak efference copy = ambiguous signals between self and external
    sources.
-   Weak efference copy + high dopaminergic gain = pathological
    amplification of internal noise, simulating hallucination-like or
    externally-attributed experiences.

## Future Work

-   Add EEG-based validation using MNE-Python.
-   Expand model to include thalamocortical loops.
-   Integrate real EEG data from your custom BCI platform.
-   Add machine-learning classifier for agency detection patterns.

## License

MIT License.

## Author

Anthony --- Neuronal Tech LLC (Computational Psychiatry & BCI
Development)
