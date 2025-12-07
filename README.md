# VisionLite-FACEID
⛓️‍💥VisionLite-FACEID

VisionLite-FACEID is a lightweight face recognition system built using MediaPipe Face Detection and LBPH (Local Binary Patterns Histogram) for face recognition. The project performs real-time face detection and identifies multiple users efficiently with minimal computational resources.

📌Features
Real-time face detection using MediaPipe
Face recognition using LBPH
Supports training with multiple user images
Lightweight and easy to run on low-power devices
Simple command-line interface

📌Project Structure
/models – Stored LBPH trained model files
main.py – Runs detection and recognition
train.py – Trains the LBPH model


📌How It Works
MediaPipe detects and extracts face regions in real time.
LBPH model compares the extracted face with trained data.
The system displays the predicted name and accuracy on screen.
