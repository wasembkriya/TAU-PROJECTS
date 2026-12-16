# Face-Tracking Camera

**Course:** Hardware Exposure Lab, Tel Aviv University
**Partner:** [Raz Tassa](https://www.linkedin.com/in/raz-tassa-3407722a6/)

A pan/tilt camera mount that keeps a person's face centred in the frame. A Python script detects the face in the webcam feed with an OpenCV Haar cascade. When the face leaves a central "dead zone", the script sends its coordinates over serial to an Arduino, which steps two servos to re-centre the camera.

The Python script is adapted from Shubham Santosh's OpenCV face tracker (credited in the file header), with a larger detection box and the dead-zone logic added.

## Files

| File | Contents |
| --- | --- |
| `face_tracking.py` | Face detection, dead-zone check, serial output (`X<x>Y<y>`) |
| `face_rec_dec9a/face_rec_dec9a.ino` | Arduino firmware: parses coordinates and drives servos on pins 9 and 10 |
| `docs/lab-report.docx` | Lab report (Hebrew) |
| `media/demo.mp4` | Demo video |

## Tools

Python, OpenCV, pySerial, Arduino (C/C++), two servo motors

## How to run

1. Upload `face_rec_dec9a` to the Arduino.
2. Install the Python dependencies:
   ```bash
   pip install opencv-python pyserial
   ```
3. Set the serial port in `face_tracking.py` (currently `com4`), then run:
   ```bash
   python face_tracking.py
   ```
4. Press `q` to quit.
