Face Recognition & Face Locking System
5-Point Landmark Pipeline (Windows)

This repository contains a real-time face recognition and face locking application built around a 5-point facial landmark pipeline, face alignment, and ArcFace-based embeddings.
The system is optimized for Windows environments and designed to work reliably with modern Python setups.

The application is capable of:

Detecting multiple faces from a live camera feed

Identifying known identities

Locking onto a selected target face

Monitoring facial actions (blink, smile, head movement)

Storing action events in a timestamped history log

------------------------------------------------------------------------

## 📁 Project Structure Overview

 Face_recognition/
│
├── .venv/                 # Virtual environment
├── buffalo_l/             # ArcFace model source
├── data/
│   ├── enroll/            # Images for enrollment
│   └── db/                # Face embeddings database
│
├── models/
│   └── embedder_arcface.onnx
│
├── src/
│   ├── __init__.py
│   ├── detect.py
│   ├── recognize.py
│   ├── haar_5pt.py
│   ├── align.py
│   ├── embed.py
│   ├── enroll.py
│   ├── evaluate.py
│   ├── face_lock.py
│   ├── action_detection.py
│   ├── history_logger.py
│   └── camera.py
│
├── init_project.py
└── README.md


------------------------------------------------------------------------

## 🐍 Python Requirement

    Python 3.12.x

------------------------------------------------------------------------

⚙️ Environment Setup (Windows)

Create and activate a virtual environment, then install dependencies:

``` powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install opencv-python numpy onnxruntime mediapipe insightface
```

🩹 MediaPipe Version Adjustment

If MediaPipe causes errors, downgrade to a stable version:

``` powershell
pip uninstall mediapipe -y
pip install mediapipe==0.10.9
```

------------------------------------------------------------------------

## 🧠 ArcFace Model Preparation

``` powershell
Copy-Item buffalo_l\w600k_r50.onnx models\embedder_arcface.onnx
```

------------------------------------------------------------------------

## ▶️ Runing application

``` powershell
python -m src.detect
```

This will initialize:

Webcam input

Face detection & recognition

Target face locking

Facial action monitoring

History logging

------------------------------------------------------------------------

## 🔒 Face Locking Summary

-   Locks onto a target identity
-   Tracks movement, blink, smile
-   Logs actions to:

```{=html}
<!-- -->
```
    history/<identity>_history_YYYYMMDDHHMMSS.txt

------------------------------------------------------------------------

## ❗ Common Errors

**ModuleNotFoundError** - Ensure `src/__init__.py` exists - Always run
with `python -m src.detect`

**MediaPipe error**

``` powershell
pip install mediapipe==0.10.9
```

------------------------------------------------------------------------

## 🎯 Notes

-   Uses 5-point landmarks
-   CPU-only ONNX
-   Windows-optimized

------------------------------------------------------------------------

🔮 Planned Improvements

FAISS-based fast similarity search

Graphical user interface (GUI)

Support for locking multiple faces

Persistent database-backed logging
