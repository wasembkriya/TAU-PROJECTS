# Hardware Exposure Lab

Lab projects from the Hardware Exposure Lab course at Tel Aviv University, done with my lab partner [Raz Tassa](https://www.linkedin.com/in/raz-tassa-3407722a6/). The firmware runs on Arduino; one project also uses a Python/OpenCV host script.

| Project | Description |
| --- | --- |
| [IR UART communication](ir-uart-communication/) | Bit-banged UART link between two Arduinos over infrared |
| [Face-tracking camera](face-tracking-camera/) | OpenCV face detection driving a pan/tilt servo mount |
| [Ball and beam PID](ball-and-beam-pid/) | PID control holding a ball at a set position on a tilting beam |
| [Gesture-controlled car](gesture-controlled-car/) | Hand-tilt glove (IMU) driving a car over a 2.4 GHz radio link |

All sketches use the standard Arduino layout (each `.ino` sits in a folder of the same name), so each one opens directly in the Arduino IDE.
