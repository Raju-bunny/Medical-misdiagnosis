Pneumonia X-Ray Misdiagnosis Prevention

This project aims to reduce misdiagnosis of Pneumonia in chest X-ray images using a Custom CNN deep learning model. It classifies images into Normal or Pneumonia and is deployed on the Snowflake Data Platform using Snowpark Container Services and Python UDF for inference.

Dataset: ~1200 Chest X-Ray images (Normal vs Pneumonia)

Model: Custom Convolutional Neural Network

Training: GPU environment via Snowpark Container Services

Deployment: Model stored and executed inside Snowflake

Output: Prediction label for uploaded medical images

Project Workflow
Upload images to Snowflake Stage → Preprocess → Train CNN → Save model → Predict via UDF

Goal

To assist radiologists in early and accurate pneumonia detection, reducing manual interpretation errors and improving clinical decisions.

How to Use
python train.py

predict("image_path.jpeg")

Prediction Result
Normal / Pneumonia