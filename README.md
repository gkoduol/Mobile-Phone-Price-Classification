# Mobile-Phone-Price-Classification 
**Project Overview**

This project uses supervised machine learning to determine whether a mobile phone's technical specifications can predict its price range.

Research Question: Can a mobile phone's technical specifications predict its price range?

The analysis compares two classification models, Logistic Regression and Decision Tree, to see how accurately they can classify phones into four price categories. The findings may help mobile phone retailers understand which specifications are most closely associated with different price levels.

**Dataset**

The dataset comes from Kaggle's Mobile Price Classification.

Records: 2,000 mobile phones

Input Features: 20 technical specifications

Target Variable: price_range

Target Categories:

0: Low cost

1: Medium cost

2: High cost

3: Very high cost

The features include battery capacity, RAM, internal memory, processor specifications, camera megapixels, pixel resolution, phone weight, and connectivity features such as Bluetooth, Wi-Fi, and 4G support.

**Methods**

The dataset was explored and prepared using Python. The analysis included checking for missing values and duplicates, reviewing category distributions, comparing feature averages, and examining correlations.

The data was divided into: 80% training data and 20% testing data

Two supervised classification models were developed using Scikit-learn:

1) Logistic Regression: Used StandardScaler to standardize input features before training.

2) Decision Tree: Used to classify phones based on learned decision rules from their specifications.

Both models were evaluated using accuracy, classification reports, and confusion matrices.

Logistic Regression performed better on the testing data, correctly classifying 386 out of 400 phones.


**Key Findings**

- RAM was the most important feature in both models.

- RAM accounted for approximately 61% of the Decision Tree's total feature importance.

- Battery capacity, pixel height, and pixel width were also important features.

- Logistic Regression performed better than Decision Tree on the test set.

- Some incorrect predictions occurred because phone specifications overlapped across price categories.


**Tools and Libraries**

Python, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn.

**Repository Contents**

- train.csv: Dataset used for the analysis.

- mobile_price_classification.ipynb: Python notebook containing data exploration, preprocessing, model training, evaluation, and visualizations.

**Conclusion**

The results suggest that mobile phone specifications can predict price categories with high accuracy on this dataset. Logistic Regression achieved 96.5% testing accuracy, with RAM being the strongest predictor in both models.

However, the dataset only contains four price categories rather than actual selling prices. Other factors, including brand, release year, and market demand, are not included and could also influence a phone's price.