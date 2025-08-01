<div id="top"></div>

[![forthebadge made-with-python](http://ForTheBadge.com/images/badges/made-with-python.svg)](https://www.python.org/)

<h3 align="center">🖐️ Hand Gesture Control using Python</h3>

<p align="center">
  A real-time hand gesture recognition project to control system functions like mouse movement and volume using your hand — no physical contact required!
  <br />
  <a href="https://github.com/Kusuma71/hand_gesture_control"><strong>View Repository »</strong></a>
</p>

---

## 🧠 Project Overview

This project allows users to control system operations such as mouse movement, clicking, and volume adjustment using hand gestures detected via webcam. It leverages computer vision and hand tracking with real-time feedback using MediaPipe and OpenCV.

---

## 📊 Key Features

- 🖱️ Control mouse pointer with index finger
- 🖐️ Gesture-based clicking and dragging
- 🔊 Volume control using thumb and index finger distance
- ⚡ Real-time hand tracking and gesture recognition
- 🎯 No external hardware required — only webcam and Python

---

## ⚙️ Technologies Used

| Type        | Tools/Packages                                  |
|-------------|--------------------------------------------------|
| 🧠 ML/CV     | MediaPipe, OpenCV                               |
| 🎯 Utility   | PyAutoGUI, AutoPy, NumPy                        |
| 🔊 Audio     | Pycaw (for system volume control)               |
| 🧪 IDE       | Jupyter Notebook / VS Code                      |
| 🖥️ Platform | Windows (recommended for Pycaw volume control)  |

---

## 📦 Python Packages Required

To install the required packages, run:


pip install opencv-python pycaw pyautogui autopy mediapipe numpy
---
**How to Run the Project**
1. Clone this repository:

git clone https://github.com/Kusuma71/hand_gesture_control.git
cd hand_gesture_control

2. Install required packages:

pip install -r requirements.txt

3. If requirements.txt is not available, manually install:

pip install opencv-python pycaw pyautogui autopy mediapipe numpy

4. Run the script:

python hand_gesture_control.py

Make sure your webcam is working and your hand is clearly visible.

----

<p align="center"> <img src="screenshots/control_mouse.png" width="400" /> <img src="screenshots/volume_control.png" width="400" /> </p>
🙋‍♀️ Developed By
S. Kusuma
📧 Priyakusuma724@gmail.com
🔗 LinkedIn
----
📄 License
This project is open-source and available under the MIT License.

<p align="right">(<a href="#top">back to top</a>)</p> ```


