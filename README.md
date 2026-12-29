# MiDAS: Cost-Sensitive Audit of an Automated Fraud System

A course audit project modeled on an automated unemployment fraud system.
The notebook asks how the decision rule changes who gets wrongly accused.

**Data:** synthetic. 50,000 simulated claimants (about 2% fraud) and a separate
4,000-record audit sample. No numbers describe the real system.

**Credit:** the simulated world, deployed rule and audit function come from the
course starter notebook. The threshold search and logistic regression model
are my additions.

## Results (50,000 simulated claimants)

| System | Findings | Recall | Precision | Wrongful accusations per 10,000 | Net value |
|---|---|---|---|---|---|
| Deployed rule ($250) | 3001 | 89.3% | 29.7% | 422.0 | -$8.77M |
| Tuned rule ($360, recall >= 80%) | 2065 | 86.5% | 41.8% | 240.4 | -$4.28M |
| Manual rule ($500) | 1383 | 82.3% | 59.4% | 112.4 | -$1.17M |
| Logistic regression (threshold 0.5, recall >= 60%) | 689 | 62.2% | 90.1% | 13.6 | +$0.90M |

![Model scores and threshold](optimal_threshold.png)

## What it shows

- The model makes far fewer wrongful accusations, but misses more fraud.
- The rule tuned on the small audit sample did worse than the hand-picked $500.
- Net value depends on assumed costs: $5,000 per false accusation and
  $2,000 gained per fraud caught.

## Run it

    pip install numpy pandas matplotlib scikit-learn jupyter
    jupyter notebook midas_fraud_audit.ipynb
