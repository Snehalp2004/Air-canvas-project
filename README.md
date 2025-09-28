🎨 AI Virtual Air Canvas

The AI Virtual Air Canvas is an interactive digital painting tool that allows users to draw in the air using hand gestures instead of traditional input devices like a mouse or stylus. With AI, Computer Vision (OpenCV), and MediaPipe, it tracks real-time hand movements to create drawings directly on a virtual canvas.

🚀 Features

✋ Contactless Drawing – Draw using hand gestures captured by webcam.

🎨 Gesture-based Controls –

One finger → Drawing mode

Two fingers → Selection mode (choose colors, tools)

Pinch gesture → Eraser

Three-finger tap → Clear canvas

⚡ Real-time Hand Tracking using MediaPipe and OpenCV.

🖌️ Smooth Strokes with optimized landmark detection and rendering.

🖼️ User-Friendly Interface – simple, interactive, and accessible.

📦 Requirements

Python 3.7+

OpenCV (opencv-python)

MediaPipe (mediapipe)

Numpy

Webcam (minimum 720p @ 30 FPS recommended)

Well-lit environment for accurate hand tracking

🛠️ Installation & Setup

Clone the repository

git clone https://github.com/your-username/air-canvas.git
cd air-canvas


Create and activate a virtual environment (recommended)

python -m venv venv
source venv/bin/activate   # Linux / Mac
venv\Scripts\activate      # Windows


Install dependencies

pip install -r requirements.txt


Run the application

python air_canvas.py

🎯 Usage

Raise your index finger to draw.

Use two fingers to switch to selection mode (choose color, clear canvas).

Perform a pinch gesture to erase.

Three-finger tap to reset the canvas.

⚠️ Constraints

Requires HD webcam (720p, 30 FPS) for accurate gesture recognition.

Works best in a well-lit environment with a plain background.

Supports single-user input only (multi-user tracking planned for future).

Performance may vary depending on CPU/GPU capabilities.

🔮 Future Scope

Multi-hand / multi-user support with different colors.

Integration with AR/VR headsets.

Shape recognition (circles, rectangles, etc.).

Gesture-based controls in other domains (e.g., gaming, presentations).

📚 References

OpenCV Documentation

MediaPipe Library

Python Official Docs
