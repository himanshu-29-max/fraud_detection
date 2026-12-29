# Fraud Detection System for a Digital Payments Platform

This project builds a fraud detection system for an online payments platform where fraud is rare (around 1.66% of transactions). Each payment is scored and routed to **APPROVE**, **REVIEW**, or **BLOCK**. Instead of using a default 0.5 probability cutoff, the review threshold is chosen from the real cost of mistakes (\$200 for a missed fraud vs \$5 for a manual review).

## Folder Structure

```text
fraud_detection/
├── fraud_detection_project.ipynb
├── data/
│   └── transactions_project.csv
└── README.md
```

## How to Run

1. Open `fraud_detection_project.ipynb` in Google Colab.
2. Upload `data/transactions_project.csv` to the Colab session storage.
3. Click **Runtime -> Run all** to run every cell from top to bottom.

## Main Results

- After cleaning duplicates, messy category labels, and impossible rows, **19,986** transactions remain with **331** fraud cases.
- Using 5-fold stratified cross-validation on the training set, **Random Forest** achieved the best mean PR-AUC (**0.456**) and was tuned with grid search (`max_depth=14`, `min_samples_leaf=20`).
- Choosing the cutoff from out-of-fold training costs gave a threshold of **0.28**, cutting test cost from **\$7,745** (at 0.5) down to **\$6,875** while catching 61 out of 83 test frauds.

*Note: All transaction data in `transactions_project.csv` is simulated for this project and does not contain any real payment records.*
