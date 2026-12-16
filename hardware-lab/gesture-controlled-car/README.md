# Gesture-Controlled Car

**Course:** Hardware Exposure Lab, Tel Aviv University
**Partner:** [Raz Tassa](https://www.linkedin.com/in/raz-tassa-3407722a6/)
**Demo video:** [LinkedIn](https://www.linkedin.com/posts/raz-tassa-3407722a6_electricalengineering-robotics-arduino-activity-7450573945692430336-PFEA)

A wireless robotic car driven by hand gestures. A glove-mounted MPU6050 measures hand tilt; the transmitter maps it to a command (forward, back, left, right or stop) and sends it over an NRF24L01 2.4 GHz link. The receiver on the car drives two DC motors through an L298N H-bridge. The chassis was custom-designed and 3D-printed.

## How it works

- **Calibration:** at start-up, the transmitter checks the MPU6050 on the I2C bus and calibrates it while the hand is held still.
- **Gesture mapping:** raw accelerometer X/Y readings beyond ±8000 select a direction; anything in between means stop.
- **Avoiding receiver lock-up:** the receiver reads at most one packet per loop and only changes the motor state when the command actually changes.
- **Noise:** decoupling capacitors and separate power stabilisation keep motor noise away from the radio.

## Hardware

| Unit | Components |
| --- | --- |
| Transmitter (glove) | Arduino Uno, MPU6050, NRF24L01 |
| Receiver (car) | Arduino Uno, NRF24L01, L298N, 2 DC motors, 4×AA battery pack |

## Files

| File | Contents |
| --- | --- |
| `TSM/TSM.ino` | Transmitter: IMU reading, gesture mapping, radio send |
| `RCV/RCV.ino` | Receiver: radio receive, motor control |
| `docs/report.pdf` | Project report |

## Tools

Arduino (C/C++), [NRFLite](https://github.com/dparson55/NRFLite) and TinyMPU6050 libraries

## How to run

1. Install the `NRFLite` and `TinyMPU6050` libraries from the Arduino Library Manager.
2. Wiring is listed in the comment at the top of each sketch (NRF24L01: CE = 7, CSN = 8, powered from 3.3 V only).
3. Upload `TSM` to the glove's Arduino and `RCV` to the car's Arduino.
4. Hold your hand still while the transmitter powers up, so it can calibrate.
