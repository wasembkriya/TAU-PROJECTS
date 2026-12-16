# IR UART Communication

**Course:** Hardware Exposure Lab, Tel Aviv University
**Partner:** [Raz Tassa](https://www.linkedin.com/in/raz-tassa-3407722a6/)

Asynchronous serial (UART) communication between two Arduinos over an infrared link, implemented in software rather than with the hardware UART. The transmitter reads a message from the Serial Monitor and sends each character as a frame of start bit, 8 data bits (LSB first), odd-parity bit and stop bit, by switching an IR LED. The receiver samples an IR sensor on an analog pin against a threshold, rebuilds the characters, and reports the total transfer time and effective bit rate.

## Files

| File | Contents |
| --- | --- |
| `TRANSMITER_oct28a/TRANSMITER_oct28a.ino` | Transmitter: IR LED on pin 7, 2500 µs bit time |
| `reciver_oct28a/reciver_oct28a.ino` | Receiver: IR sensor on A1, threshold-based bit detection |
| `docs/lab-report.docx` | Lab report <!-- TODO: this file is empty (2 bytes); replace it with the real report or remove it --> |

## Tools

Arduino (C/C++), Arduino IDE

## How to run

1. Upload `TRANSMITER_oct28a` to one Arduino and `reciver_oct28a` to a second one.
2. Open the Serial Monitor of both boards at 9600 baud.
3. Type a message into the transmitter's Serial Monitor; it appears on the receiver side with timing statistics.
