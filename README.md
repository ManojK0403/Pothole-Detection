# Pothole Detection using CNN

A real-time pothole detection system built using Convolutional Neural Networks and YOLOv5. The model classifies road surface images as either pothole or plain road.

## About

Potholes are a major cause of road accidents in India. This project automates detection using deep learning, replacing slow and expensive manual inspection. The system can process live camera feeds and classify road conditions in real time.

## Results

- Test accuracy: 95%
- AUC score: 0.999
- YOLOv5 precision: 0.982 | recall: 0.980 | mAP@0.5: 0.974

## Dataset

- 30,000 road images (8,218 pothole + 21,782 plain road)
- 80/20 train-test split
- Augmentation: horizontal flip

## Tech Stack

- Python, TensorFlow, Keras, OpenCV
- YOLOv5 for object detection
- Google Colab for training

## Setup

```bash
git clone https://github.com/<your-username>/pothole-detector.git
cd pothole-detector
pip install tensorflow opencv-python numpy matplotlib scikit-learn
```

## Run

Open `pothole-detection.ipynb` in Jupyter or Google Colab and run all cells. Update the dataset paths to point to your local or Drive folder.

For inference on a single image, upload it when prompted and the model will output whether it's a pothole or plain road image.
