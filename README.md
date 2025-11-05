Facial Emotion Recognition using OpenCV and DeepFace
Overview
This project implements real-time facial emotion recognition using a webcam feed. It uses OpenCV for video capture and basic face detection (optional) and the DeepFace library for facial emotion analysis leveraging state-of-the-art deep learning models.

Linkdin:https://www.linkedin.com/in/bhuvan-gowda-h-k-4ba8b5318

GitHub : https://github.com/bhuvanvokkaliga29


![WhatsApp Image 2025-11-05 at 15 05 09_2ca5ef91](https://github.com/user-attachments/assets/1324c2c2-e18a-41e8-a42d-c15bed8d8cce)

The system can detect seven primary human emotions:

Angry

Disgust

Fear

Happy

Sad

Surprise

Neutral

Face detection is performed via configurable backends such as OpenCV Haar cascades, MTCNN, or RetinaFace.

Features
Real-time webcam video capture and display

Accurate face detection using DeepFace's built-in detectors

Emotion recognition using pre-trained deep learning models

Configurable face detector backend for different environments

Bounding box and emotion label overlay on detected faces

Easy to run locally with standard Python and OpenCV setup

Installation
Clone the repository or download project files.

Create a Python 3 virtual environment (recommended):

bash
python -m venv env
source env/bin/activate  # On Windows use env\Scripts\activate
Install dependencies:

bash
pip install -r requirements.txt
Dependencies include:

OpenCV for video handling

DeepFace for face detection and emotion recognition

Additional detector packages: mtcnn or retina-face for improved detection accuracy (optional)

Usage
Run the main emotion detection script:

bash
python emotion.py
The webcam feed opens in a window with bounding boxes drawn around faces.

The dominant recognized emotion is shown as a label near the detected face.

Press q to exit the webcam window.

Configuration
You can change the face detector backend in the script (emotion.py):

python
detector_backend = 'mtcnn'  # Options: 'opencv', 'mtcnn', 'retinaface'
Adjust the face detection parameters or video source as needed for your environment.

Troubleshooting
Make sure your webcam is accessible and not used by other programs.

If the window does not show, check if GUI backend support is installed for OpenCV.

Change detector backend if face detection is unreliable in your lighting or camera.

For installation issues, ensure all packages are updated and compatible with your system Python version.

License
This project is licensed under the MIT License.

Acknowledgments
OpenCV

DeepFace

Face detection models: MTCNN, RetinaFace, OpenCV Haar cascades
