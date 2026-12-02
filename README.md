# Chemistry → Quality: Predicting Expert Ratings from Lab Measurements

Can lab chemistry (acidity, residual sugar, sulfates, alcohol) predict how expert tasters will score a product? Two end-to-end analyses of the UCI **Wine Quality** dataset take that question from raw distributions to PCA and cross-validated model selection. They cover the statistical and modeling fundamentals the rest of this repo builds on.

| Notebook | Covers |
|---|---|
| [Distributions, linear models, and PCA](01_distributions_pca_and_outliers.ipynb) (white wine) | Feature distributions, conditional distributions, least-squares regression, single-feature model search, principal components and how correlation shows up in them, z-score outlier detection |
| [EDA and cross-validated model comparison](02_eda_and_cross_validated_model_selection.ipynb) (red wine) | Exploratory analysis, correlation matrix, linear regression vs. decision tree vs. k-nearest neighbors, k-fold cross-validation, scikit-learn pipelines with scaling |

<sub>Final projects for Mathematical Foundations of Data Science (DX601) and Programming Toolkit for Data Science (DX602), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2025.</sub>
