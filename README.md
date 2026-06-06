# Medical Diagnostic API

This project is being developed as part of my learning journey in Data Science and Artificial Intelligence.

The goal of this project is to build a medical image analysis system that can help identify diseases from medical scans and generate a professional diagnostic report. The system is designed to support different types of medical images in the future, while the first implementation focuses on chest X-rays.

A chest X-ray image is uploaded to the system and processed by a deep learning model. The model predicts the most likely condition and provides a confidence score. The prediction is then combined with an AI language model to generate a structured report containing findings, impressions, and recommendations.

The generated report can be downloaded as a PDF and users can ask follow-up questions about the report through a question-answering interface.

This project is being built with a modular design so that additional scan types such as MRI, CT scans, and retinal images can be added later without changing the overall architecture.

Current features include:

Chest X-ray disease classification

Prediction confidence scoring

REST API using FastAPI

AI-generated diagnostic reports

PDF report generation

Question answering based on generated reports

Technologies used in this project include Python, FastAPI, Deep Learning, ResNet50, Large Language Models, ReportLab, and GitHub.

Project Structure

backend/

Contains the FastAPI application and API endpoints.

models/

Stores trained machine learning and deep learning models.

data/

Contains datasets used for training and testing.

reports/

Stores generated PDF reports.

notebooks/

Contains experiments, data exploration, and model training notebooks.

docs/

Contains architecture diagrams and project documentation.

Future Improvements

Support for MRI scans

Support for CT scans

Support for retinal image analysis

Improved model performance

Cloud deployment

User authentication and report history

This project is currently under development and new features will be added as the project progresses.
