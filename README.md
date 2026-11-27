# Machine Learning Workflow for the Prediction of AbTYR Inhibitors

This repository contains the datasets and KNIME workflows used in the study entitled:

"Machine learning-based workflow for the prediction of Agaricus bisporus tyrosinase inhibitors"

## Repository contents

- AbTYR_inhibitors_dataset.xlsx – Dataset containing 1,195 compounds, including SMILES, experimental IC₅₀ values, and bibliographic references.
- Training_set.xlsx – Training dataset used for machine learning model development.
- Validation_set.xlsx – Validation dataset used for model optimization and evaluation.
- Test_set.xlsx – Independent test dataset used to assess predictive performance.
- KNIME_workflow_Morgan_K-NN.knwf – Final KNIME workflow implementing the selected k-NN model based on Morgan fingerprints.
- ML_consensus_predictions.xlsx – Predictions obtained using the consensus classification approach.
- Moderate_Set_kNN_Predictions.xlsx – Experimental IC₅₀ values and predicted activity classes for 110 moderately active compounds (30 ≤ IC₅₀ < 80 µM), obtained using the selected k-NN–Morgan model.

## Software

- KNIME Analytics Platform v5.5.2
