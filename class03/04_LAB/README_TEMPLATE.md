## Week 12 Class 3 — Investigation

### Analytical question

1. Is there a relationship between alcohol content and proline concentration?
2. How strongly are flavanoids associated with proline levels?
3. Do these relationships remain consistent across the three wine classes, or are they influenced by class membership?

### Data source, version and licence

Dataset: scikit-learn Wine Dataset (unmodified educational version provided for the lab)

File: wine_UCI_sklearn_PUBLIC_unmodified.csv

The dataset contains chemical measurements for wines belonging to three classes and is used for educational and analytical purposes. 【3-882f7e】

### Steps to reproduce

python -m pip install -r requirements.txt

Run the Jupyter notebook:

jupyter notebook

Open the Week 12 Class 3 notebook and execute all cells from top to bottom.

### Evidence-backed findings

1. Alcohol and proline showed a positive overall relationship. Wines with higher alcohol measurements generally tended to have higher proline values.

2. Flavanoids and proline demonstrated a positive association, indicating that wines with greater flavanoid concentrations frequently exhibited higher proline measurements.

3. Group comparisons revealed noticeable differences among wine classes. Class 0 generally showed higher alcohol, flavanoid, and proline values than the other classes, highlighting the importance of examining within-class patterns in addition to overall correlations.

### Limitations and alternative explanations

1. The dataset is observational, so correlations cannot be interpreted as causal relationships.

2. Several observed relationships may be partially explained by differences between wine classes. Class membership may act as a confounding factor when interpreting overall correlations.

Alternative explanation:
Some apparent relationships in the combined dataset may arise because individual wine classes possess distinct chemical profiles rather than because of a direct association between the variables themselves.

### AWS scenario reflection

If this analysis were conducted in an AWS environment, services such as Amazon S3 could store datasets and visualizations, while Amazon SageMaker could support scalable exploratory analysis and model development. Cloud-based workflows would improve reproducibility, collaboration, and storage management while maintaining version-controlled analytical assets.

### GitHub Pull Request URL

Add the URL of your completed Pull Request here after submission.
