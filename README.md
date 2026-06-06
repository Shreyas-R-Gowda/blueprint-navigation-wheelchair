# Blueprint Navigation System

Blueprint Navigation System is a Flask-based indoor navigation prototype for a smart wheelchair robot. It takes a labeled floor-plan image, detects room names with OCR, converts the plan into a robot-safe occupancy grid, plans a route with A*, and publishes movement commands to an ESP32 wheelchair controller through Firebase Realtime Database.

This project was developed collaboratively with my friend as part of a blueprint-based assistive navigation system. This repository adds a GitHub-ready project description and setup guide while preserving the original implementation structure.

## Features

- Upload JPG/PNG blueprint images through a web dashboard
- Detect room labels, dimensions, and orientation markers with OCR
- Convert floor plans into raw and inflated occupancy grids using OpenCV
- Plan collision-aware routes with A* pathfinding
- Convert planned paths into robot commands such as `F30`, `R90`, and `L45`
- Send command queues to Firebase for ESP32 execution
- Track command completion and robot pose in the UI
- Support manual movement controls and browser voice destination commands
- Include ESP32 firmware variants with and without ultrasonic obstacle detection
- Include sample blueprint images and generated grid/path outputs for testing

## System Architecture

```text
Blueprint image
  -> OCR room and dimension parsing
  -> OpenCV wall mask extraction
  -> Raw occupancy grid
  -> Safety-margin inflated grid
  -> A* path planner
  -> Motion command generation
  -> Firebase command queue
  -> ESP32 stepper-motor wheelchair
```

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
|-- app.py                              # Flask API and web server
|-- blueprint_parser.py                 # OCR room, dimension, orientation parser
|-- grid_generator.py                   # Wall extraction and occupancy grid generation
|-- astar.py                            # A* planner and command conversion
|-- firebase_queue.py                   # Firebase Realtime Database queue publisher
|-- esp_log_receiver.py                 # UDP log receiver for ESP32 serial output
|-- templates/index.html                # Browser dashboard
|-- wheelchair_esp32/                   # Firmware with ultrasonic obstacle detection
|-- wheelchair_esp32_no_sensor/         # Firmware without ultrasonic sensor
|-- test_blueprint*.jpg                 # Sample blueprint inputs
|-- grid_raw.jpg                        # Example raw grid output
|-- grid_inflated.jpg                   # Example inflated grid output
|-- path_result.jpg                     # Example path output
|-- GUIDE.md                            # Detailed hardware and run guide
|-- TODO.md                             # Working notes
`-- requirements.txt                    # Python dependencies
```

## Requirements

### Software

- Python 3.10+
- `pip`
- Chrome or Edge for browser voice commands
- Arduino IDE with ESP32 board support for firmware uploads

### Hardware

- ESP32 DevKit
- Two 28BYJ-48 stepper motors
- Two ULN2003 motor drivers
- Optional HC-SR04 ultrasonic sensor
- External 5V supply for motors
- Shared ground between ESP32 and motor power supply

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
python -m pip install -r requirements.txt
```

EasyOCR installs PyTorch-related dependencies, so the first install can take a while.

### 3. Configure Firebase

The server can be explored locally without Firebase credentials, but hardware command publishing and pose sync require Firebase Realtime Database.

Create a `.env` or `.env.local` file in the project root:

```env
FIREBASE_CREDENTIALS=path-to-service-account.json
FIREBASE_DATABASE_URL=https://your-project-default-rtdb.region.firebasedatabase.app
```

Service-account JSON files and `.env` files are ignored by git. Do not commit Firebase credentials or WiFi secrets.

### 4. Run the web app

```bash
python app.py
```

Open:

```text
http://localhost:5000
```

## Basic Workflow

1. Upload a blueprint image.
2. Wait for room detection and grid generation.
3. Set the robot pose by clicking the map.
4. Select a detected room or use voice navigation.
5. Watch the route, command queue, Firebase status, and robot pose update.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/` | Web dashboard |
| POST | `/upload` | Upload and parse a blueprint |
| GET | `/is-free` | Check whether a grid cell is free |
| POST | `/set-pose` | Set robot pose by grid row, column, and heading |
| POST | `/navigate` | Plan a path to a room and publish commands |
| GET | `/status` | Read current server, robot, grid, and queue state |
| GET | `/get-command` | Poll the next local command |
| POST | `/command-done` | Mark a command complete and advance pose |
| GET | `/grid.png` | Render current grid overlay |
| GET | `/path.png` | Render current path overlay |
| GET | `/debug_grid.png` | Render simplified grid debug image |
| GET | `/free-mask.png` | Render inflated free-space mask |
| GET | `/raw-mask.png` | Render raw free-space mask |
| GET | `/firebase-debug` | Inspect Firebase queue/status data |
| POST | `/manual-move` | Queue or apply manual movement commands |

## ESP32 Firmware

Two firmware builds are included:

- `wheelchair_esp32/wheelchair_esp32.ino`: uses HC-SR04 obstacle detection
- `wheelchair_esp32_no_sensor/wheelchair_esp32_no_sensor.ino`: simpler test build without obstacle sensing and with UDP logging

Before flashing:

1. Update WiFi SSID/password in the `.ino` file.
2. Update Firebase API key and database URL if needed.
3. Install Arduino libraries:
   - Firebase ESP Client
   - AccelStepper
4. Select `ESP32 Dev Module` and the correct COM port in Arduino IDE.

Default motor pins:

| Motor | IN1 | IN2 | IN3 | IN4 |
| --- | --- | --- | --- | --- |
| Left | GPIO 13 | GPIO 12 | GPIO 14 | GPIO 27 |
| Right | GPIO 26 | GPIO 23 | GPIO 25 | GPIO 32 |

Run the wireless log receiver for the no-sensor firmware:

```bash
python esp_log_receiver.py
```

## Notes

- [GUIDE.md](GUIDE.md) contains detailed wiring, calibration, Firebase structure, and troubleshooting steps.
- The generated route respects the inflated grid when possible. If a route cannot be found, the backend can fall back to raw or doorway-opened grid planning and reports the fallback in the response.
- Firebase is optional for local UI experimentation, but required for ESP32 queue execution.

## Collaboration Note

This repository is based on a project I worked on with my friend. I added the README, project description, and GitHub presentation polish so the work can be shared clearly from my own GitHub repository.
