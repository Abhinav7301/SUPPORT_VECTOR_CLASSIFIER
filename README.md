# Support Vector Classifier

A comprehensive machine learning project implementing Support Vector Machines (SVM) for binary and multi-class classification tasks. This repository contains implementations, experiments, and documentation for understanding and applying SVMs.

## Overview

Support Vector Machines are powerful supervised learning algorithms used for both regression and classification. This project demonstrates practical implementations of SVM classifiers with various kernels and optimization techniques.

## Features

- **Multiple Kernel Functions**: Linear, RBF, Polynomial, and Sigmoid kernels
- **Binary Classification**: Two-class classification problems
- **Multi-class Classification**: One-vs-Rest and One-vs-One strategies
- **Hyperparameter Tuning**: Grid search and random search implementations
- **Performance Metrics**: Accuracy, Precision, Recall, F1-Score, and Confusion Matrix
- **Visualization**: Decision boundaries, ROC curves, and feature importance plots

## Installation

```bash
# Clone the repository
git clone https://github.com/Abhinav7301/SUPPORT_VECTOR_CLASSIFIER.git
cd SUPPORT_VECTOR_CLASSIFIER

# Install required dependencies
pip install -r requirements.txt
```

## Requirements

- Python 3.8+
- scikit-learn
- NumPy
- Pandas
- Matplotlib
- Seaborn

## Project Structure

```
SUPPORT_VECTOR_CLASSIFIER/
├── data/                 # Dataset files
├── src/                  # Source code
│   ├── svm_classifier.py # Main SVM implementation
│   ├── utils.py          # Utility functions
│   └── visualization.py   # Plotting utilities
├── notebooks/            # Jupyter notebooks for experimentation
├── tests/                # Unit tests
├── requirements.txt      # Project dependencies
└── README.md             # This file
```

## Usage

### Basic Example

```python
from src.svm_classifier import SVMClassifier
from sklearn.datasets import load_iris

# Load dataset
X, y = load_iris(return_X_y=True)

# Create and train SVM classifier
classifier = SVMClassifier(kernel='rbf', C=1.0)
classifier.fit(X, y)

# Make predictions
predictions = classifier.predict(X)
```

## Experiments

Experiments with different datasets and kernels are documented in the `notebooks/` directory. Check out:

- `notebooks/iris_classification.ipynb` - Classification on Iris dataset
- `notebooks/parameter_tuning.ipynb` - Hyperparameter optimization
- `notebooks/kernel_comparison.ipynb` - Comparison of different kernels

## Results

Performance benchmarks on standard datasets:

| Dataset | Kernel | Accuracy | Precision | Recall | F1-Score |
|---------|--------|----------|-----------|--------|----------|
| Iris | RBF | 98.0% | 0.98 | 0.98 | 0.98 |
| Wine | Linear | 97.2% | 0.97 | 0.97 | 0.97 |

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Author

**Abhinav7301**

## Contact

For questions or feedback, feel free to reach out.

---

*Last updated: January 2026*
