# Bias–Variance Playground (Model Complexity Simulator)

## Project Theme
Choosing the right model complexity.

This project is an interactive simulator that demonstrates the
bias–variance tradeoff by allowing users to experiment with
dataset noise, size, and model complexity.

---

## Features
- Synthetic dataset generator (y = sin(x) + noise)
- Linear Regression (underfitting demonstration)
- Decision Tree with depth control
- Neural Network (MLP) with configurable capacity
- Train vs Validation error curves
- Automatic overfitting detection with suggestions
- Minimal React frontend for interaction

---

## Tech Stack
**Backend**
- FastAPI
- scikit-learn
- NumPy, Pandas

**Frontend**
- React
- Chart.js

---

## How to Run the Project

### Backend
```bash
cd backend
venv\Scripts\activate
python -m uvicorn app.main:app --reload
