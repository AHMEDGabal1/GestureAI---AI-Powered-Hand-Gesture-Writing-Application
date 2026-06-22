# GestureAI — AI-Powered Hand Gesture Writing Application

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python)](https://python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?style=for-the-badge&logo=opencv)](https://opencv.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Google-4285F4?style=for-the-badge&logo=google)](https://mediapipe.dev/)

A full-stack application that uses **AI hand tracking** to enable virtual writing, erasing, and gesture-based UI control in real-time.

> **Note**: This repository is under active development. The architecture and features below outline the planned implementation.

## Overview

GestureAI leverages computer vision and machine learning to track hand landmarks in real-time, allowing users to:

- **Write** in the air using finger gestures
- **Erase** content with hand motions
- **Control UI** elements through gesture recognition
- **Save** and export written content

## Planned Architecture

### Backend (Python)
- **Hand Tracking**: MediaPipe Hands for landmark detection
- **Computer Vision**: OpenCV for frame processing and rendering
- **Gesture Recognition**: Custom ML models for gesture classification
- **API Layer**: FastAPI for real-time communication

### Frontend
- Real-time canvas rendering
- Gesture configuration panel
- Saved notes management
- Settings and calibration UI

### Data Flow
```
Camera → OpenCV → MediaPipe → Gesture Recognition → Canvas Rendering
                                                          ↓
                                                    UI Controls
```

## Features (In Development)

- Real-time hand landmark tracking (21 points per hand)
- Air writing with index finger tracking
- Erase mode (palm/fist gesture)
- Gesture-based UI controls (scroll, click, drag)
- Multi-color drawing palette
- Canvas save/export functionality
- Calibration for different hand sizes
- Low-latency processing pipeline

## Tech Stack (Planned)

- **Computer Vision**: OpenCV 4.x
- **Hand Tracking**: MediaPipe Hands
- **Backend API**: FastAPI (Python)
- **Frontend**: React / TypeScript
- **Real-time Comms**: WebSocket

## Getting Started (When Ready)

```bash
git clone https://github.com/AHMEDGabal1/GestureAI---AI-Powered-Hand-Gesture-Writing-Application.git
cd GestureAI---AI-Powered-Hand-Gesture-Writing-Application
# Setup instructions will be added as code is committed
```

## License

MIT

## Author

**Ahmed Elsayed** — AI Engineer
- GitHub: [@AHMEDGabal1](https://github.com/AHMEDGabal1)
- Specialization: Computer Vision, AI Agents, LLMs, Intelligent Automation
