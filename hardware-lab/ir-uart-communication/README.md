# IR UART Communication

**Course:** Hardware Exposure Lab, Tel Aviv University
**Partner:** [Raz Tassa](https://www.linkedin.com/in/raz-tassa-3407722a6/)

Asynchronous serial (UART) communication between two Arduinos over an infrared link, implemented in software rather than with the hardware UART. The transmitter reads a message from the Serial Monitor and sends each character as a frame of start bit, 8 data bits (LSB first), odd-parity bit and stop bit, by switching an IR LED. The receiver samples an IR sensor on an analog pin against a threshold, rebuilds the characters, and reports the total transfer time and effective bit rate.

## Files

| File | Contents |
| --- | --- |
| `TRANSMITER_oct28a/TRANSMITER_oct28a.ino` | Transmitter: IR LED on pin 7, 2500 µs bit time |
| `reciver_oct28a/reciver_oct28a.ino` | Receiver: IR sensor on A1, threshold-based bit detection |

## Tools

Arduino (C/C++), Arduino IDE
