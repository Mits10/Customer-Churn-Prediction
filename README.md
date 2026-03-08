# customer-churn-mlops

This project is a production-style ML system for customer churn prediction.

## Features
- Data preprocessing pipeline
- Multiple model experiments
- MLflow experiment tracking
- Best-run model loading
- FastAPI inference service
- Dockerized deployment
- GitHub Actions CI

## Stack
- Python
- scikit-learn
- MLflow
- FastAPI
- Docker
- GitHub Actions

## Run training
python -m app.train

## Run API
uvicorn api.main:app --reload

## Run tests
pytest