# Ball and Beam PID Control

**Course:** Hardware Exposure Lab, Tel Aviv University
**Partner:** [Raz Tassa](https://www.linkedin.com/in/raz-tassa-3407722a6/)
**Demo post:** [LinkedIn](https://www.linkedin.com/posts/raz-tassa-3407722a6_electricalengineering-controltheory-arduino-ugcPost-7401915491608354817-WUDr)

A control system for the classic ball-and-beam setup: a servo tilts the beam to drive a ball to a target position and hold it there. An ultrasonic sensor measures the ball's position, and a PID controller computes the servo angle. To reduce jitter, the code averages the last 10 readings, runs the PID loop every 40 ms and ignores errors inside a ±1.5 cm deadband.

## Files

| File | Contents |
| --- | --- |
| `PID_AdaptiveTunings/PID_AdaptiveTunings.ino` | PID controller, sensor filtering and servo output |
| `docs/lab-report.docx` | Lab report with preparation questions, modelling and tuning (Hebrew) |
| `media/demo.mp4` | Demo video |

## Tools

Arduino (C/C++), [PID_v1](https://github.com/br3ttb/Arduino-PID-Library) library, Servo library, ultrasonic distance sensor

## How to run

1. Install the `PID` library by Brett Beauregard from the Arduino Library Manager.
2. Wire the servo to pin 9 and the ultrasonic sensor to TRIG = 10 and ECHO = 11.
3. Upload `PID_AdaptiveTunings` and open the Serial Monitor at 115200 baud.
