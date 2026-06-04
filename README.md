# Blueprint Navigation Wheelchair

A smart indoor navigation prototype that converts a building blueprint into a navigable grid, detects rooms, plans an A* route, and sends movement commands to an ESP32-based wheelchair robot through Firebase Realtime Database.

This project was developed collaboratively with my friend as part of a blueprint-based assistive navigation system. This repository includes the web dashboard, blueprint parsing logic, path planning, Firebase command queue, and ESP32 firmware used to run the robot prototype.

## Features

- Upload a hospital or building blueprint image from the web interface
- Detect room labels and estimate navigation targets from the floor plan
- Convert blueprint walls and walkable areas into a grid map
- Inflate obstacles based on wheelchair size and safety margin
- Set the robot start position directly on the map
- Generate shortest paths using A* pathfinding
- Convert paths into robot movement commands
- Send commands to Firebase for ESP32 execution
- Support manual robot controls from the dashboard
- Optional voice commands such as "go to lab" or "navigate to ICU"
- ESP32 firmware variants with and without ultrasonic obstacle sensing

## Tech Stack

- Python
- Flask
- OpenCV
- EasyOCR / Tesseract OCR
- NumPy
- Firebase Admin SDK
- HTML, CSS, and JavaScript
- ESP32 Arduino firmware
- AccelStepper
- Firebase ESP Client

## Project Structure

```text
.
├── app.py
├── astar.py
├── blueprint_parser.py
├── firebase_queue.py
├── grid_generator.py
├── templates/
│   └── index.html
├── wheelchair_esp32/
│   └── wheelchair_esp32.ino
├── wheelchair_esp32_no_sensor/
│   └── wheelchair_esp32_no_sensor.ino
├── GUIDE.md
├── TODO.md
└── requirements.txt
```

## Getting Started

### 1. Create a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

On Windows:

```powershell
python -m venv venv
venv\Scripts\activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Firebase

Create a `.env` file in the project root:

```env
FIREBASE_CREDENTIALS=path-to-your-firebase-admin-key.json
FIREBASE_DATABASE_URL=https://your-project-default-rtdb.firebaseio.com
```

Keep Firebase credential files private. They are intentionally ignored by git.

### 4. Run the Flask app

```bash
python app.py
```

Open the dashboard at:

```text
http://localhost:5000
```

## ESP32 Setup

Use one of the firmware folders depending on the hardware configuration:

- `wheelchair_esp32_no_sensor/` for the base robot movement prototype
- `wheelchair_esp32/` for the version with HC-SR04 ultrasonic obstacle sensing

Install these Arduino libraries before flashing:

- Firebase ESP Client by Mobizt
- AccelStepper by Mike McCauley

For detailed wiring, Firebase rules, and full run instructions, see [GUIDE.md](GUIDE.md).

## Collaboration Note

This repository is based on a project I worked on with my friend. I added this GitHub-ready README and project description so the work can be presented clearly in my own repository while preserving the original project structure and implementation.
