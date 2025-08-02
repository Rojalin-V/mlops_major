# MLOps Major Assignment

This repository contains an end-to-end implementation of a **Linear Regression pipeline** with training, evaluation, quantization, testing, and Docker containerization, aligned with MLOps best practices.

---

## Project Structure

```bash
.
├── .github/workflows/ci.yml      # GitHub Actions workflow file for CI
├── src/                          # Source code
│   ├── train.py                  # Model training
│   ├── predict.py                # Inference using trained model
│   ├── quantize.py               # Model weight quantization
│   └── utils.py                  # Utilities for loading data, compression etc.
├── tests/
│   └── test_train.py             # Unit tests for training logic
├── model.joblib                  # Trained sklearn model (generated after train.py)
├── requirements.txt              # Python dependencies
├── Dockerfile                    # Docker container for inference
└── README.md                     # This file
```

---

## How to Run

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Train the Model

```bash
python src/train.py
```

> Output example:

```
R2 Score: 0.5758
MSE: 0.5559
```

### 3. Quantize the Model

```bash
python src/quantize.py
```

> Output example:

```
Quantization quality: good (max diff: 0.000002)
R2 (quant): 0.5758
MSE (quant): 0.5559
```

### 4. Run Predictions

```bash
python src/predict.py
```

> Output example:

```
Sample Predictions: [0.7191, 1.7640, 2.7096, 2.8389, 2.6046]
```

---

## Run Tests

```bash
PYTHONPATH=. pytest tests/
```

> All tests should pass

---

## Docker Support

### 1. Build Docker Image

```bash
docker build -t mlops-lr .
```

### 2. Run Docker Container

```bash
docker run mlops-lr
```

> Output will show model predictions.

---

## CI/CD - GitHub Actions

On every push to `main`, the following jobs run:

* Unit tests
* Model training and quantization
* Docker build and test run

> Check `.github/workflows/ci.yml` for details.

---

## Model Performance Summary

| Metric               | Value  |
| -------------------- | ------ |
| R2 Score             | 0.5758 |
| MSE                  | 0.5559 |
| Max Pred Error (QZ)  | 9.8753 |
| Mean Pred Error (QZ) | 0.5332 |

---

