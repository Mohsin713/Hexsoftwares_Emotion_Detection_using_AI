# Real-Time Emotion Detection using AI
## Project Overview
This project demonstrates a **Real-Time Emotion Detection System** using AI.  
It detects emotions such as **angry, happy, sad, surprise, fear, disgust, and neutral** from a live webcam feed using **DeepFace** and **OpenCV**.  
The system analyzes your face in real-time and displays the **dominant emotion** along with a confidence percentage.

## Features
- Real-time face detection using OpenCV and Haarcascade.  
- Emotion detection using **DeepFace** pretrained models (no manual model file required).  
- Displays emotion label and confidence on the webcam feed.  
- Works without any additional heavy model downloads.

## How It Works
1. Open the webcam feed.  
2. Haarcascade detects your face in each frame.  
3. The face is analyzed using **DeepFace** for emotion recognition.  
4. The detected emotion and confidence are displayed in real-time.
5. Press `q` to exit the webcam.

## Run the program:
python emotion_detection.py

## Requirements
Python 3.8 or higher

## Libraries:
opencv-python

numpy

tensorflow

deepface

tf-keras

## Files in This Project
emotion_detection.py :	Main Python script for webcam emotion detection

requirements.txt :	List of required Python libraries

emotion_dataset.csv :	Sample text-based emotion dataset (optional, not used in this project)

## Notes
Ensure good lighting for best results.

Faces should be clearly visible to the webcam.

The CSV file is optional and is not used in this face-based project.

## Technologies Used
Python

OpenCV (Face detection)

DeepFace (Emotion recognition)

TensorFlow (Backend for DeepFace)

NumPy

## Author
Mohsin Ullah

CS Student at COMSATS University Abbottabad

Internship Project – Hex Softwares Pvt Ltd

## License
This project is for educational purposes.
