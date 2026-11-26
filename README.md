# 🤖 AURA – Autonomous Unified Robotic Assistant

**AURA (Autonomous Unified Robotic Assistant)** is an intelligent voice-controlled robotic assistant developed to assist visitors and students within an educational campus environment.

The system combines voice recognition, face detection, robotic movement, obstacle detection, and AI-powered responses to provide an interactive and intelligent assistance experience.

AURA is designed to answer campus-related queries, provide department directions, recognize voice commands, and navigate through basic robotic movements.

---

## ✨ Key Features

### 🎙️ 1. Voice Recognition
- Recognizes user commands through a microphone.
- Uses the Vosk speech recognition engine.
- Supports voice-controlled robotic movements.
- Understands common conversational and campus-related queries.

### 👁️ 2. Face Detection
- Detects human faces using a camera.
- Uses OpenCV and Haar Cascade Classifier.
- Displays detected faces with bounding boxes.
- Provides an interactive visual experience.

### 🚗 3. Robotic Movement
- Supports four basic movement commands:
  - Move Forward
  - Move Backward
  - Turn Left
  - Turn Right
- Supports an emergency-style stop command through voice or web controls.
- Controls four DC motor channels using Raspberry Pi GPIO.

### 🚧 4. Obstacle Detection
- Uses an ultrasonic sensor to measure distance.
- Detects obstacles in front of the robot.
- Blocks forward movement when an obstacle is detected within the configured safety threshold of 30 cm.

### 🧠 5. AI-Powered Assistance
- Provides predefined responses to frequently asked questions.
- Answers questions related to Jeppiaar Engineering College.
- Provides information about departments, facilities, and campus locations.
- Uses Groq API with a Llama model as a cloud-based fallback for unanswered questions.

### 🌐 6. Web-Based Robot Control
- Includes a Flask-based web server.
- Provides a web interface for robot control.
- Supports movement commands through web requests.
- Streams the camera feed through a video endpoint.

### 🔊 7. Voice Feedback
- Provides spoken responses to user queries.
- Uses speech synthesis for interactive communication.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OpenCV | Face detection and image processing |
| Raspberry Pi | Main hardware controller |
| Vosk | Offline speech recognition |
| PyAudio | Microphone input |
| Flask | Web-based robot control |
| Groq API | AI-powered response generation |
| Llama 3.1 | AI response model |
| RPi.GPIO | Motor and sensor control |
| NumPy | Audio and image processing |

---

## 🔌 Hardware Requirements

- Raspberry Pi
- Raspberry Pi Camera Module
- USB Microphone
- DC Motors (4 motors)
- Motor Driver Module
- Ultrasonic Sensor (HC-SR04 or compatible)
- Robot Chassis
- Battery / Power Supply
- Display (800 × 480 recommended)

---

## 📂 Project Structure

```text
AURA/
│
├── main_aura.py
│   └── Main robotic assistant application
│
├── face_detect.py
│   └── Standalone face detection module
│
├── boot_animation.py
│   └── Boot animation display
│
├── sim_mic.py
│   └── Simulated microphone audio input
│
├── test_motors.py
│   └── Individual motor testing
│
├── test_voice.py
│   └── Voice recognition testing
│
├── start.sh
│   └── Application startup script
│
├── eyes_boot.gif
│   └── Boot animation asset
│
└── models/
    └── haarcascade_frontalface_default.xml
```

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/AURA.git
```

### 2. Navigate to the Project Directory

```bash
cd AURA
```

### 3. Install Required Python Packages

```bash
pip install opencv-python numpy flask groq vosk pyaudio
```

**Note:** Raspberry Pi-specific packages, including Picamera2 and RPi.GPIO, must also be installed and configured for your Raspberry Pi OS environment.

### 4. Configure Required Models

Download and configure the required Vosk speech recognition model.

The main application currently expects:

```text
/home/aura/AURA/model/vosk-model-small-en-in-0.4
```

Ensure the Haar Cascade XML file and speech recognition model paths match your system configuration.

### 5. Configure Groq API

To enable cloud-based AI responses, add your Groq API key securely.

Get your API key from:

https://console.groq.com/

Do not upload API keys or other credentials to GitHub.

---

## 🚀 Running the Project

Start the main application using:

```bash
python3 main_aura.py
```

Alternatively, execute the startup script:

```bash
chmod +x start.sh
./start.sh
```

The application initializes the camera, motor GPIO, voice recognition, ultrasonic monitoring, and Flask web server.

---

## 🎮 Voice Commands

| Voice Command | Robot Action |
|---|---|
| Forward | Moves forward |
| Backward | Moves backward |
| Left | Turns left |
| Right | Turns right |
| Stop | Stops the motors |

Users can also ask questions about the college, departments, campus facilities, and general information.

---

## 🏫 Campus Assistance

AURA includes a predefined knowledge base containing information about:

- Jeppiaar Engineering College
- Electronics and Communication Engineering Department
- Computer Science and Engineering Department
- Information Technology Department
- Artificial Intelligence and Data Science Department
- Admission Office
- Placement Cell
- Library
- Canteen
- Auditorium
- Seminar Hall
- Hostel and Transportation Facilities

---

## 🌐 Web Interface

The Flask server runs on port **5000**.

The application includes a web-based control interface and camera streaming functionality.

Access the interface from a browser using:

```text
http://<RASPBERRY_PI_IP>:5000
```

Make sure the computer or mobile device is connected to the same network as the Raspberry Pi.

---

## 🔮 Future Enhancements

- Advanced autonomous navigation.
- GPS-based outdoor navigation.
- Improved AI conversational capabilities.
- Multilingual voice interaction.
- Object recognition and tracking.
- Advanced obstacle avoidance.
- Real-time campus navigation.
- Integration with a college information database.

---

## 🎯 Project Objective

The primary objective of AURA is to develop an intelligent robotic assistant capable of interacting with people, answering campus-related questions, detecting faces, and performing basic robotic movements.

The project aims to demonstrate the practical integration of Artificial Intelligence, Robotics, Computer Vision, Embedded Systems, and Human-Robot Interaction.

---

## 👩‍💻 Development Team

Developed by students of the **Electronics and Communication Engineering Department, Jeppiaar Engineering College**.

**Team Members:**
- Akula Mahalakshmi
- Alena Biju
- Janani P
- Kaviya A

---

## 📄 License

This project is developed for educational and academic purposes.

Add an appropriate open-source license before permitting public reuse and distribution.
