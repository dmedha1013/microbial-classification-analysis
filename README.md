# Microbial Classification Analysis

## Research Overview

This repository contains the computational implementation and datasets associated with the research manuscript:

**Evaluating a Decision Tree Classifier for Rule Defined Environmental Categories in a Synthetic Microbial Dataset**

This study evaluates the ability of a decision tree classifier to reproduce predefined environmental categories using synthetic observations derived from microbial temperature and pH records.

## Research Objectives

- Generate synthetic microbial environmental observations.
- Calculate temperature boundary distance and absolute pH distance.
- Assign categories using predefined mathematical rules.
- Evaluate decision tree classifiers across multiple tree depths.
- Perform organism-grouped validation.
- Examine classifier performance near programmed decision boundaries.

## Data Sources

The microbial environmental records were obtained from:

- [TEMPURA Database](https://doi.org/10.1264/jsme2.ME20074)
- [The Microbe Directory](https://doi.org/10.12688/gatesopenres.12772.1)

## Technologies Used

- Python
- Google Colab
- NumPy
- pandas
- scikit-learn
- Matplotlib

## Reproducing the Analysis

1. Download the Jupyter Notebook and required dataset.
2. Open the notebook in Google Colab.
3. Upload the required input dataset.
4. Execute the data preparation and analysis cells.
5. Run the final manuscript outputs cell to generate figures, tables, and evaluation results.

## Scientific Limitations

The synthetic classification labels were generated using predetermined mathematical rules rather than independent experimental measurements.

The results demonstrate the classifier's ability to approximate programmed classification rules, not its ability to predict experimentally measured microbial growth, survival, or viability.

The selected boundary probes are not representative of general classification accuracy.

## Citation

If you use this repository or its computational methodology in academic work, please cite the associated research manuscript:

*Evaluating a Decision Tree Classifier for Rule Defined Environmental Categories in a Synthetic Microbial Dataset.*

Publication details will be provided when available.

## License

The original source code is licensed under the MIT License. See the LICENSE file for details.

Third-party microbial data remain subject to their respective original licensing terms.
