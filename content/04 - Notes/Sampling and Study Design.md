# Sampling and Study Design
---

**Sampling error**: Caused because only a portion of the population is sampled
**Non-sampling error**: Caused by incorrect sampling schemes or techniques (avoid selection bias, non-response bias, investigator bias, etc.)

**Simple random sampling**: Units are collected from the population independently and all equally likely to be sampled

| Term                                     | Meaning                                                             | Example                                                   |
| ---------------------------------------- | ------------------------------------------------------------------- | --------------------------------------------------------- |
| **Population**                           | The entire group or process of interest                             | All items produced by a factory                           |
| **Parameter** $\theta$                   | A numerical feature of the population or model                      | Mean lifetime $\mu$, variance $\sigma^2$, defect rate $p$ |
| **Sample** $X_1,\dots,X_n$               | Observations collected from that population                         | Lifetimes of $n$ sampled items                            |
| **Statistic** $T(X_1,\dots,X_n)$         | A function of the sample that does not depend on unknown parameters | Sample mean $\bar X$, sample variance $S^2$               |
| **Estimator** $\hat\theta$               | A statistic used to estimate a parameter                            | $\hat p=X/n$                                              |
| **Estimate** $\hat\theta(x_1,\dots,x_n)$ | The numerical value after observing the data                        | $\hat p=0.08$                                             |

An estimator is a [random variable](/notes/random-variables) **before** sampling; an estimate is its realized value. Uppercase $X_i,\bar X,S$ denotes random quantities; lowercase $x_i,\bar x,s$ denotes observed values
