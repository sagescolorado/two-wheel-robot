# Xbox-Controlled Two-Wheel Robot

**Status:** In progress · **Category:** Robotics

Two-wheel robot with Xbox One Bluetooth control, ultrasonic obstacle detection and PID speed control on Power Wheels motors.

## Hardware
- Raspberry Pi 4 + Arduino (serial link)
- XY-160D motor controller
- 12 V Power Wheels motors with Hall encoders
- Ultrasonic sensor
- Xbox One Bluetooth controller

## Software
- Python (Pi) + Arduino sketch

## Features
- A = 50% speed, Y = 100%, X = stop, B = auxiliary motor
- Obstacle stop

## Next steps
- [ ] PID tuning with encoder feedback

## Code
Source runs on: **Pi 4 + Arduino**. Push updates from that machine with [`sync-to-github.sh`](https://github.com/sagescolorado/sagescolorado.github.io/blob/main/tools/sync-to-github.sh):

```bash
./sync-to-github.sh two-wheel-robot /path/to/project
```

## Secrets
Wi-Fi, MQTT, API keys and tokens live in a git-ignored `.env` (see `.env.example`) — never in committed code.

---
Part of the [Sages Colorado project portfolio](https://sagescolorado.github.io/).
