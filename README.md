# Medical Diagnostic API

This is a project that uses AI to analyse medical images and generate a simple diagnostic report.

The system starts with chest X-ray images. The goal is to detect conditions like pneumonia, tuberculosis, COVID-19, and normal cases.

It also creates a written report using AI and allows users to download it as a PDF.

-----------------------------------------------------

## What this project does

You upload a medical image
The system predicts the disease
It gives a confidence score
It generates a simple medical report
You can download the report as a PDF
You can also ask questions about the report

-----------------------------------------------------

## Current features

Chest X-ray image classification
Deep learning model using ResNet50
FastAPI backend
AI generated report (Findings, Impression, Recommendations)
PDF report generation
Simple question answering from report

-----------------------------------------------------

## Tech used

Python
FastAPI
Deep Learning (ResNet50)
AI Language Model
ReportLab (for PDF)

-------------------------------------------------------

## Project structure

backend
API code (FastAPI)

models
Saved AI models

data
Dataset used for training

reports
Generated PDF reports

notebooks
Model training experiments

docs
Project diagrams and notes

-------------------------------------------------------

## Future work

Add MRI scan support
Add CT scan support
Add retina scan support
Improve accuracy
Deploy on cloud

----------------------------------------------------

This project is still in progress and will keep improving over time.
