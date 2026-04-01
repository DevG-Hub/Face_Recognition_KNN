# Face Recognition Project

This project demonstrates a simple face recognition system using machine learning techniques. It consists of two main components: data collection from webcam and face detection using a custom KNN (K-Nearest Neighbors) algorithm.

## Project Structure

- `Face Recognition1 - Data Collection.ipynb`: Jupyter notebook for collecting face data from webcam. It captures images, detects faces using Haar cascades, and stores face information in numpy arrays.
- `Face Recognition2 - Detection using KNN.ipynb`: Jupyter notebook for face recognition. It loads the collected data and uses a custom KNN implementation to identify faces in real-time video stream.
- `Dataset/faces/`: Directory containing the collected face data stored as numpy arrays.

## Requirements

- Python 3.x
- OpenCV (`opencv-python`)
- NumPy

Install the required packages using pip:

```
pip install opencv-python numpy
```

## Usage

1. **Data Collection**:
   - Run `Face Recognition1 - Data Collection.ipynb`
   - Enter the name of the person when prompted
   - The script will capture face images from your webcam and save them to the Dataset/faces/ directory

2. **Face Recognition**:
   - Run `Face Recognition2 - Detection using KNN.ipynb`
   - The script will load the training data and start real-time face recognition from your webcam
   - Press 'q' to quit

## Notes

- Ensure your webcam is accessible and not in use by other applications
- The Haar cascade classifier uses OpenCV's pre-trained frontal face detector
- The KNN algorithm is implemented from scratch. For learning purposes.