# Machine Learning Fundamentals with Python

Hands-on examples for learning how to fit and evaluate basic machine learning models with scikit-learn. The lessons use the Iris dataset and synthetic data. They run without downloading datasets.

## Open the notebook

[View the notebook and saved results on GitHub](machine_learning_fundamentals.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/HAFIZ-SHAHRYAR/machine-learning-fundamentals/blob/main/machine_learning_fundamentals.ipynb)

In Colab, run all cells from top to bottom. To run locally with Python 3.12, activate a virtual environment and use the commands below.

```bash
python -m pip install -r requirements.txt
python -m pip install jupyterlab
python -m jupyterlab machine_learning_fundamentals.ipynb
```

## Algorithms

| Algorithm | Task | How it works |
| --- | --- | --- |
| Linear regression | Regression | Fits a weighted sum of features by minimizing squared error. |
| Logistic regression | Classification | Uses weighted feature scores to estimate class probabilities. |
| k-nearest neighbors | Classification | Predicts by voting among nearby training examples. |
| Decision tree | Classification | Splits examples with a sequence of feature thresholds. |
| Random forest | Classification | Combines predictions from many randomized decision trees. |
| Gaussian naive Bayes | Classification | Models each feature with a class-specific Gaussian and assumes conditional independence across features. |
| Support vector machine | Classification | Learns a separating boundary with a margin. The example uses an RBF kernel. |
| K-means | Clustering | Alternates between assigning points to the nearest centroid and updating the centroids. |

## Read the results

- **Regression** compares linear regression against predicting the training mean. Mean absolute error is in the units of the target and lower is better. R² compares squared error with a constant reference and can be negative.
- **Classification** compares models on the same stratified holdout split. Accuracy is the fraction of correct predictions. Macro F1 gives each species equal weight. Scaling for distance-based and linear models is fitted on training data inside their pipelines. The majority-class baseline shows how much the models improve on a simple rule.
- **Clustering** fits K-means without class labels. The silhouette score describes cluster separation on the fitted data. Adjusted Rand measures agreement with the known synthetic groups, which are used only for evaluation. Both scores are descriptive for this generated dataset.

## Try it yourself

1. Change the tree's `max_depth` and compare the results. Use cross-validation on the training set if you want to select a depth, then evaluate once on the held-out test set.
2. Increase `cluster_std` to make the groups overlap and see how the two clustering metrics respond.
3. For a bioinformatics extension, consider samples from multiple donors. If each donor contributes multiple rows, split by donor to keep the same donor out of both training and evaluation. Use a documented phenotype and compare against a simple baseline.

The holdout scores illustrate the metrics. A single split of a small teaching dataset gives a limited basis for ranking algorithms.
