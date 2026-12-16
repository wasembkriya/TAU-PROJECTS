# TAU Projects

Projects and assignments from my B.Sc. in Electrical Engineering at Tel Aviv University (expected 2028). They cover analog circuit design, CMOS VLSI design, embedded and control systems on Arduino, and object-oriented programming in Python and MATLAB.

## Projects

### Analog electronics
| Project | Description |
| --- | --- |
| [Three-stage NMOS amplifier](analog-electronics/three-stage-nmos-amplifier/) | 42 dB band-pass amplifier with a differential output, designed and verified in PSpice |

### VLSI
| Project | Description |
| --- | --- |
| [Intro to VLSI assignments](vlsi/intro-to-vlsi/) | CMOS gate design in Cadence Virtuoso: NMOS switch resistance, complex-gate layout with DRC/LVS/extraction, and inverter vs. NOR power and delay |

A larger four-person VLSI design project will be added here in the future.

### Hardware Exposure Lab (Arduino)
| Project | Description |
| --- | --- |
| [IR UART communication](hardware-lab/ir-uart-communication/) | Software UART with parity between two Arduinos over an infrared link |
| [Face-tracking camera](hardware-lab/face-tracking-camera/) | OpenCV face detection steering a pan/tilt servo camera mount |
| [Ball and beam PID](hardware-lab/ball-and-beam-pid/) | PID controller balancing a ball at a target position on a servo-driven beam |
| [Gesture-controlled car](hardware-lab/gesture-controlled-car/) | IMU glove controlling a 3D-printed car over an NRF24L01 radio link |

### Programming

Written entirely by hand in early 2024, when AI coding tools were not yet good enough for this kind of work.

| Project | Description |
| --- | --- |
| [Hotel management](programming/hotel-management-oop/) | Python OOP model of hotel rooms, guests and minibars |
| [Car garage](programming/car-garage-oop/) | MATLAB class hierarchy for cars moving through a repair garage |

## Repository layout

```
analog-electronics/   analog circuit design (OrCAD PSpice)
vlsi/                 CMOS VLSI design (Cadence Virtuoso)
hardware-lab/         Arduino lab projects
programming/          Python and MATLAB coursework
```

Each project folder has its own README with details.
