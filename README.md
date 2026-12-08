# Pneumonia-Chest-XRay-Classification
Deep learning-based chest X-ray classification using CNN and MobileNetV2 transfer learning, achieving 81.88% test accuracy and 0.9355 ROC-AUC, with a Streamlit educational demonstration.
# Pneumonia Chest X-Ray Classification Using Deep Learning

## Project Overview

An end-to-end deep learning project for binary chest X-ray image classification using CNN and MobileNetV2 transfer learning.

The project includes data preprocessing, exploratory data analysis, model training, threshold optimization, performance evaluation and an interactive Streamlit application.

## Technologies Used

- Python
- TensorFlow and Keras
- MobileNetV2
- NumPy and Pandas
- Scikit-learn
- Matplotlib and Seaborn
- Streamlit
- Jupyter Notebook

## Dataset Summary

| Dataset | Images |
|---|---:|
| Training | 3,807 |
| Validation | 946 |
| Testing | 618 |
| Total | 5,371 |

## Models Implemented

- Baseline Convolutional Neural Network (CNN)
- MobileNetV2 Transfer Learning

MobileNetV2 was selected based on its superior validation ROC-AUC of 0.9881.

## Final Model Performance

| Metric | Result |
|---|---:|
| Test Accuracy | 81.88% |
| Precision | 78.83% |
| Recall | 97.16% |
| Specificity | 56.28% |
| F1-Score | 87.04% |
| ROC-AUC | 0.9355 |
| Average Precision | 0.9548 |

## Key Features

- Duplicate image removal
- Filename-based patient-group separation
- Image preprocessing and augmentation
- Class imbalance handling
- Transfer learning
- Classification threshold optimization
- Confusion matrix and ROC analysis
- Model serialization and verification
- Interactive Streamlit application

## Project Structure

```text
Pneumonia-Chest-XRay-Classification/
├── Pneumonia_Final_Submission.ipynb
├── Pneumonia_Final_MobileNetV2.keras
├── Pneumonia_Model_Config.json
├── pneumonia_app.py
├── Pneumonia_Project_Results/
├── requirements.txt
└── README.md
```

## Run the Application

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Place the authorized dataset in the expected local dataset directory.

Launch the Streamlit application:

```bash
streamlit run pneumonia_app.py
```

## Limitations

The model has relatively low specificity and requires further independent validation. Patient grouping was inferred from filenames rather than verified patient records.

## Disclaimer

This project is strictly for educational and research demonstration purposes. It is not intended for medical diagnosis or clinical decision-making.
