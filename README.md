# Backward Elimination for Feature Selection

This project demonstrates the implementation of backward elimination for feature selection in machine learning models, specifically using logistic regression for binary classification.

## Overview

Backward elimination is a feature selection technique that starts with all features and iteratively removes the least significant features based on their p-values. This helps in:

- Reducing model complexity
- Improving model performance
- Eliminating multicollinearity
- Reducing overfitting

## Project Structure

```
aiml_backwardelimination/
├── backward_elimination.py    # Main implementation
├── requirements.txt          # Python dependencies
└── README.md                # This file
```

## Features

- **Logistic Regression Model**: Uses statsmodels for detailed statistical analysis
- **Automatic Feature Removal**: Iteratively removes features with p-values > significance level
- **Statistical Summary**: Provides comprehensive model statistics including p-values, R-squared, and more
- **Binary Classification**: Designed for pass/fail prediction based on study hours and previous exam scores

## Installation

1. Clone or download this repository
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Dependencies

- `pandas`: Data manipulation and analysis
- `scikit-learn`: Machine learning utilities
- `statsmodels`: Statistical modeling and analysis

## Usage

### Running the Example

```bash
python backward_elimination.py
```

### Sample Dataset

The current implementation uses a sample dataset with:
- **StudyHours**: Number of hours studied (1-10)
- **PrevExamScore**: Previous exam score (30-85)
- **Pass**: Binary outcome (0 = Fail, 1 = Pass)

### Understanding the Output

The script will:
1. Display the initial model summary with all features
2. Show which features are being removed and their p-values
3. Display the final model summary with only significant features

## How Backward Elimination Works

1. **Start with all features**: Begin with the complete feature set
2. **Fit the model**: Train the model using all current features
3. **Check p-values**: Identify the feature with the highest p-value
4. **Remove if insignificant**: If p-value > significance level (0.05), remove the feature
5. **Repeat**: Continue until all remaining features are significant
6. **Final model**: Use only the significant features

## Customization

### Using Your Own Data

To use your own dataset, modify the data dictionary in `backward_elimination.py`:

```python
data = {
    'Feature1': [value1, value2, ...],
    'Feature2': [value1, value2, ...],
    'Target': [0, 1, 0, 1, ...]  # Binary target variable
}

df = pd.DataFrame(data)
X = df[['Feature1', 'Feature2']]  # Select your features
y = df['Target']  # Select your target
```

### Adjusting Significance Level

Change the significance level to be more or less strict:

```python
significance_level = 0.01  # More strict (1%)
# or
significance_level = 0.10  # Less strict (10%)
```

## Example Output

```
                            OLS Regression Results                            
==============================================================================
Dep. Variable:                    Pass   R-squared:                       0.XXX
Model:                            OLS   Adj. R-squared:                  0.XXX
Method:                 Least Squares   F-statistic:                     X.XXX
Date:                [Date]            Prob (F-statistic):              0.XXX
Time:                        [Time]     Log-Likelihood:                 -X.XXX
No. Observations:                  10   AIC:                             XX.XXX
Df Residuals:                       8   BIC:                             XX.XXX
Df Model:                           2                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const          -X.XXXX     X.XXX     -X.XXX      0.XXX      -X.XXX      -X.XXX
StudyHours      X.XXXX     X.XXX      X.XXX      0.XXX      -X.XXX       X.XXX
PrevExamScore   X.XXXX     X.XXX      X.XXX      0.XXX      -X.XXX       X.XXX
==============================================================================
```

## Applications

This backward elimination implementation is useful for:

- **Academic Performance Prediction**: Predicting student success based on study habits
- **Medical Diagnosis**: Identifying significant factors in medical outcomes
- **Business Analytics**: Finding key predictors in business metrics
- **Any Binary Classification**: Where feature selection is important

## Limitations

- Assumes linear relationships between features and target
- May not work well with highly correlated features
- Requires sufficient sample size for reliable p-values
- Only works with continuous or categorical features

## Future Enhancements

- Add support for different model types (Random Forest, SVM, etc.)
- Implement forward selection as an alternative
- Add cross-validation for more robust feature selection
- Include feature importance visualization
- Support for multi-class classification

## Contributing

Feel free to submit issues, feature requests, or pull requests to improve this implementation.

## License

This project is open source and available under the MIT License.
