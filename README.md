# Gravitational-Wave Signal Detection: Random Forest vs. CNN

A machine-learning project for classifying gravitational-wave (GW)
strain segments as **signal** or **noise**, comparing a classical Random
Forest (RF) baseline with a Convolutional Neural Network (CNN).

> **Research note:** The reported CNN scores are exceptionally high on
> the current test split. They should be interpreted as results on this
> dataset and split---not as evidence of reliable detection of
> previously unseen astrophysical events. Independent-event and
> independent-noise validation is needed.

## Project Overview

This notebook builds a signal/noise classification pipeline using
gravitational-wave strain data and simulated signal injections. It
compares:

-   **Random Forest (RF):** a classical machine-learning baseline using
    engineered features.
-   **Convolutional Neural Network (CNN):** a deep-learning model that
    learns patterns from the input segments.

The workflow includes data preparation, preprocessing, model training,
evaluation, and visualization.

## Reported Results

The following values are from the recorded experiment:

  Metric                     Random Forest      CNN
  ------------------------ --------------- --------
  Accuracy                          0.8206   0.9960
  Precision                         0.8630   1.0000
  Recall                            0.7621   0.9919
  F1-score                          0.8094   0.9960
  ROC-AUC                           0.9214   1.0000
  Average Precision (AP)            0.9251   1.0000

The evaluation used 1,984 samples (992 per class), with 496 samples in
the test set. The recorded test groups were `GW150914_L1` and
`GW170104_L1`; training and testing were separated by detector/group in
the experiment.

**Important limitation:** If detector, event, injection, or
preprocessing characteristics differ systematically between training and
testing, the model may learn dataset-specific cues. The CNN's
near-perfect results require further validation using unseen events,
independent noise periods, varied signal-to-noise ratios, and a
carefully designed group split.

## Main Workflow

1.  Obtain gravitational-wave strain data from the Gravitational Wave
    Open Science Center (GWOSC).
2.  Prepare strain segments and construct signal/noise examples using
    the notebook's injection and labeling procedure.
3.  Preprocess the segments for model input.
4.  Train and evaluate the Random Forest and CNN.
5.  Compare classification metrics and diagnostic plots.

The notebook contains the detailed implementation and experiment
outputs.

## Repository Contents

-   `GW_Signal_Detection_RF_vs_CNN.ipynb` --- main notebook containing
    the workflow, model comparison, and visualizations.
-   `README.md` --- project description and reproducibility notes.

## Requirements

The notebook uses Python and scientific-computing / machine-learning
libraries. The exact package versions should be taken from the notebook
environment or a project requirements file.

Common dependencies include:

-   NumPy
-   pandas
-   Matplotlib
-   scikit-learn
-   TensorFlow / Keras
-   PyCBC
-   GWOSC data access tools

## Running the Notebook

1.  Clone this repository:

    ``` bash
    git clone https://github.com/Moalhusseini/GW-Signal-Detection-RF-vs-CNN.git
    cd GW-Signal-Detection-RF-vs-CNN
    ```

2.  Install the required packages in a Python environment.

3.  Open the notebook in Jupyter.

4.  Run the cells in order.

Some data may be downloaded from GWOSC and cached locally. Large data
files and trained model artifacts are not necessarily included in this
repository.

## Reproducibility

-   Random seed: `42`
-   Downloaded strain data were cached during the experiment.
-   Model comparison results were saved to a CSV file.
-   A group-based data split was used to reduce leakage between related
    samples.

For full reproducibility, record the package versions, data release
identifiers, data segment selection, injection settings, preprocessing
parameters, and split definition.

## Limitations

-   The experiment uses simulated signal injections; performance on
    these examples does not automatically transfer to real-time or
    operational GW detection.
-   Injection procedures can introduce artifacts that models may learn.
-   The selected events, detectors, noise periods, and preprocessing may
    limit generalization.
-   High test metrics do not replace evaluation on independent
    astrophysical events and unseen noise data.
-   The injection amplitude procedure should not be described as
    calibrated optimal SNR unless that calculation is explicitly
    implemented.

## References and Data Provenance

-   Gravitational Wave Open Science Center (GWOSC): https://gwosc.org/
-   GWOSC Tutorials: https://gwosc.org/tutorials/
-   PyCBC Waveform Documentation:
    https://pycbc.org/pycbc/latest/html/waveform.html
-   Abbott, B. P., et al. (2019). *GWTC-1: A Gravitational-Wave
    Transient Catalog of Compact Binary Mergers Observed by LIGO and
    Virgo during the First and Second Observing Runs*. **Physical Review
    X, 9**, 031040. https://doi.org/10.1103/PhysRevX.9.031040
-   Usman, S. A., et al. (2016). *The PyCBC search for gravitational
    waves from compact binary coalescence*. **Classical and Quantum
    Gravity, 33**, 215004.
    https://doi.org/10.1088/0264-9381/33/21/215004

GW strain data were obtained from GWOSC and are subject to the
applicable data-release documentation and usage terms.

## Disclaimer

This repository is an educational and research project. It is not an
operational gravitational-wave detection system and should not be used
to make scientific detection claims without independent validation.
