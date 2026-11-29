# AI Face Emotion and Persona Overlay

## Project Overview
AI Face Emotion and Persona Overlay is a Python-based computer vision project that uses a webcam to detect and analyze human facial expressions in real time.

The project uses OpenCV for video capture and image processing, MediaPipe for face-related computer vision tasks, and DeepFace for facial emotion analysis.

## Features
- Real-time webcam access
- Facial expression analysis
- Emotion detection
- Live visual display using OpenCV
- AI-powered facial analysis

## Technologies Used
- Python
- OpenCV
- MediaPipe
- DeepFace
- NumPy
- ONNX Runtime

## Project Structure

```text
AI-Face-Emotion-and-Persona-Overlay/
│
├── emotion_hud.py
├── README.md
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project folder

```bash
cd AI-Face-Emotion-and-Persona-Overlay
```

### 3. Install required libraries

```bash
python -m pip install opencv-contrib-python mediapipe deepface numpy onnxruntime
```

### 4. Run the project

```bash
python emotion_hud.py
```

Allow webcam access when prompted.

## Requirements
- Python
- Webcam
- Internet connection for downloading required AI models on first use

## Future Improvements
- Improve the graphical user interface.
- Add more detailed emotion analysis.
- Introduce personalized persona descriptions.
- Add emotion history and analytics.
- Improve real-time detection performance.

## Author
Developed as an AI and Computer Vision project.

## License
This project is intended for educational and learning purposes.
