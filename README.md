# Face Detection and Recognition System

A Python-based face detection and recognition project developed using OpenCV, SQLite, and Jupyter Notebook.

## Overview

This project aims to build a system that can detect faces through a webcam, register people, and recognize registered individuals.

The project is being developed step by step, starting with face detection and database setup.

## Technologies Used

- Python
- OpenCV (opencv-contrib-python)
- NumPy
- Pandas
- Matplotlib
- SQLite
- Jupyter Notebook

## Current Features

- Webcam access and image capture.
- Face detection using OpenCV Haar Cascade.
- Drawing bounding boxes around detected faces.
- SQLite database creation for storing registered people's names and IDs.

## Planned Features

- Face registration through webcam capture.
- Face recognition using LBPH.
- Identification of unknown faces.
- Updating existing face registrations.
- A simple menu for accessing the system's features.

## Project Structure

```text
face-detector/
│
├── Face_Recognition_System.ipynb
├── face_database.db
├── dataset/
├── trainer/
└── README.md
```

## Installation

Install the required libraries:

```bash
pip install opencv-contrib-python==4.11.0.86
pip install numpy==1.26.4 pandas matplotlib ipykernel
```

SQLite is included with Python, so no separate installation is required.

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

2. Open the project folder.
3. Start Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `Face_Recognition_System.ipynb`.
5. Run the notebook cells in order.
6. Allow webcam access when prompted.

## Privacy

Face images and biometric data should only be collected with the person's permission. Avoid uploading personal face images or private registration data to public repositories.

## Project Status

**In Development**

This project is currently at the face detection and database setup stage. Face registration and recognition are planned for the next development stages.
