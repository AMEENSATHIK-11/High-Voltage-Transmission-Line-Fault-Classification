High-Voltage Transmission Line Fault Classification

This project uses machine learning to classify faults in high-voltage transmission lines using electrical, environmental, and sensor measurements. The objective is to identify different fault types and support faster power-grid fault diagnosis.

Project Overview

The project analyzes transmission-line data and predicts the type of fault present in each record.

The workflow includes:

- Data exploration and preprocessing
- Column-name cleaning
- Feature selection
- Missing-value imputation
- Stratified train-test splitting
- Random Forest model training
- Model evaluation using accuracy and classification reports
- Confusion-matrix visualization
- Feature-importance analysis
- Example fault prediction

## Dataset

The dataset contains 15,000 records and 38 columns.

The target variable is `Fault_Type`, containing the following classes:

- Normal
- Single_Line_to_Ground
- Line_to_Line
- Double_Line_to_Ground
- Three_Phase
- Three_Phase_to_Ground
- Open_Conductor
- High_Impedance_Fault

The model uses 24 numeric features, including voltage, current, frequency, power, impedance, load, weather conditions, harmonic distortion, signal-to-noise ratio, and sensor health measurements.

## Machine Learning Model

A Scikit-learn pipeline was created using:

1. Median imputation for missing values
2. Random Forest Classifier with 100 trees

The data was divided using an 80/20 stratified split:

- Training samples: 12,000
- Testing samples: 3,000
- Random state: 42

Results

The baseline Random Forest model achieved:

- Accuracy: 17.77%
- Macro F1-score: 0.10
- Weighted F1-score: 0.13

These results represent an initial baseline. Further feature engineering, hyperparameter tuning, class balancing, and testing with other machine learning algorithms may improve the performance.

Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

Installation

Install the required libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
