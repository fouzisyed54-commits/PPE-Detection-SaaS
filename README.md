# AI-Powered PPE Detection SaaS

## Project Overview
An AI-powered Personal Protective Equipment (PPE) Detection system designed to identify safety equipment compliance using Computer Vision and YOLO.

The project aims to improve workplace safety by detecting PPE-related objects in construction environments.

## Technologies Used
- Python
- YOLO (Ultralytics)
- OpenCV
- FastAPI
- Pandas
- NumPy
- Evidently AI
- Google Colab

## Key Features
- Automated PPE detection using YOLO.
- Trained object detection model.
- Image-based prediction.
- REST API for PPE predictions.
- Model data drift detection.
- Drift monitoring and reporting.
- Model backup and verification.

## Project Structure
- `PPE_Detection_SaaS (1).ipynb` - Complete project notebook.
- `best.pt` - Trained YOLO model weights.

## Model Monitoring
The project includes data drift monitoring using the Evidently library.

It compares reference and current data to identify changes in:
- Prediction confidence
- Number of detections
- Image brightness

## Project Results
- YOLO model training completed.
- Prediction API tested successfully.
- Model backup verified.
- Data drift detection completed.
- Monitoring summary generated successfully.

## Future Improvements
- Cloud deployment.
- Real-time camera integration.
- Web-based monitoring dashboard.
- Automated drift alerts.
- Production deployment.

## Author
Fouziya S

## Project Type
Computer Vision | Deep Learning | AI SaaS
