# Statistical Validation Methodology

---

## Overview
- **Research Question:**  
  Does the internal score predict downstream performance?
- **Importance of Validation:**  
  Ensures reliability of internal metrics for model performance.

---

## Evaluation Framework
- **Three Steps:**  
  1. **Compute Internal Scores**  
  2. **Measure Linear Probing Accuracy**  
  3. **Statistical Analysis**  
- **Goal:**  
  Establish a robust correlation between internal scores and performance metrics.

---

## Statistical Methods
- **Correlation Analysis:**  
  - **Pearson's r:**  
    - Formula:  
      \[ r = \frac{Cov(X, Y)}{\sigma_X \sigma_Y} \]
  - **Kendall's τ:**  
    - Formula:  
      \[ \tau = \frac{(C - D)}{\frac{1}{2}n(n-1)} \]  
    - Where C = number of concordant pairs, D = number of discordant pairs.

---

## Ranking Analysis
- **Tests Used:**  
  - **Friedman Test:**  
    - Non-parametric test for comparing multiple related samples.
  - **Nemenyi Post-hoc Test:**  
    - Identifies which groups differ after the Friedman test.

---

## Example
- **Dataset:**  
  8 Models on CIFAR-10  
- **Correlation Results:**  
| Model | Internal Score | Downstream Performance | Pearson's r | Kendall's τ |
|-------|----------------|-----------------------|--------------|-------------|
| Model 1 | 0.85 | 0.80 | 0.90 | 0.70 |
| Model 2 | 0.65 | 0.60 | 0.75 | 0.50 |
| Model 3 | 0.90 | 0.85 | 0.95 | 0.80 |

---

## Validation Criteria
- **Strong Internal Metrics:**  
  - |r| > 0.7  
  - |τ| > 0.5  
  - p < 0.05
- **Weak Internal Metrics:**  
  - |r| ≤ 0.5  
  - |τ| ≤ 0.3  
  - p ≥ 0.05

---

## Summary
- **Table of Statistical Methods:**  
| Method | Success Criteria |
|--------|------------------|
| Pearson's r | |r| > 0.7 |
| Kendall's τ | |τ| > 0.5 |
| Friedman Test | p < 0.05 |
| Nemenyi Test | p < 0.05 |

- **Conclusion:**  
  A strong internal metric is crucial for predicting downstream performance effectively.