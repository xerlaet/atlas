# Statistical Inference
---

**Statistical inference** uses sample data to learn about a population or data-generating process, while quantifying uncertainty

## Estimation
**Point estimation:** Represent an unknown parameter with a single value
- [Method of Moments](/notes/method-of-moments) - Match sample and population moments
- [Maximum Likelihood Estimation](/notes/maximum-likelihood-estimation) - Maximize likelihood of observed data

**Interval estimation:** Express uncertainty about a parameter with a range
- [Confidence Intervals](/notes/confidence-intervals) - Construct intervals with long-run coverage

Estimates can be evaluated by their [bias and variability](/notes/bias-variance-and-noise).

## Hypothesis Testing
How compatible are the data with a specified claim?
- [Hypothesis Testing](/notes/hypothesis-testing) - Assess evidence against a specified claim

## Broader Approaches
- [Bayesian Inference](/notes/bayesian-inference) - Update prior beliefs using observed data
- [Bootstrapping](/notes/bootstrapping) - Estimate sampling uncertainty through resampling

## Common Inference Problems
Estimation and testing applied to specific population features
- [Inference for Means](/notes/inference-for-means) - Estimate and test population means
- [Inference for Variances](/notes/inference-for-variances) - Estimate and test population variances
- [Inference for Proportions](/notes/inference-for-proportions) - Estimate and test population proportions
- [Chi-Square Tests](/notes/chi-square-tests) - Test categorical fit and association

## A Practical Workflow
1. **Define the question and target.** Identify the population, parameter or contrast, and whether the aim is descriptive, predictive, or causal.
2. **Assess the design.** Check sampling, assignment, pairing/clustering, missingness, and potential selection or measurement problems.
3. **Choose and, when appropriate, prespecify the analysis.** Select the method, confidence level, hypotheses, and handling of multiple comparisons before using results to choose analysis.
4. **Inspect relevant data and diagnostics.** Use summaries and plots to assess outliers, distributions, and model fit.
5. **Check conditions and calculate.** Assess assumptions for the chosen procedure; consider alternatives or sensitivity analyses when needed.
6. **Report and interpret.** Give the estimate, uncertainty, contextual importance, and limitations; for testing, include hypotheses and the $p$-value.
