# QuickFoods MLOps Lab 1

Reproducible ML project for estimating delivery time at QuickFoods.

## Features
- distance_km
- items_count
- is_peak_hour (0 or 1)
- traffic_level (1 to 3)

## Target
- delivery_time_min

## Setup
1. Create virtual environment: `python -m venv venv`
2. Activate: `venv\Scripts\activate` (Windows) or `source venv/bin/activate` (Linux/Mac)
3. Install requirements: `pip install -r requirements.txt`

## Training
Run: `python src/train.py`

This trains a Linear Regression model and saves it to `models/delivery_time_model.pkl`