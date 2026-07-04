# Gyro Remote Control - Phone App

A Flutter Android app for gyroscope-based remote control using the gyro remote protocol.

## Architecture

This is Agent 1's workspace (Autopilot mode).

### Key Features:

- **Sensors**: gyroscope + accelerometer via sensors_plus
- **Modes**: 
  - Cursor mode (60Hz delta streams with deadzone filtering)
  - Gesture mode (200ms window detection for flick/twist/jerk)
- **Filtering**: Complementary filter for gyro drift correction (NOT raw integration)
- **Connection**: Manual IP:port entry + mDNS discovery on LAN
- **Calibration**: Zero gyro bias when phone is flat
- **Protocol**: Uses protocol/spec.md schema for WebSocket messages

### Protocol Compliance:

All WebSocket messages must conform to `protocol/spec.md`:
- `cursor_delta`: {dx, dy, sensitivity}
- `gesture_event`: {gesture, confidence, data}
- `calibrate`: {}
- `ack`: {message_id, status, error}

### Safety Considerations:

- Deadzone filtering prevents accidental cursor movement
- Confidence thresholds on gesture detection
- Sensitivity controls prevent runaway input

### Implementation Plan Required:

Before writing any code, produce a comprehensive implementation plan that includes:
1. Module structure and dependencies
2. Sensor integration approach
3. Gesture detection algorithm
4. Complementary filter implementation
5. WebSocket client architecture
6. UI/UX design for connection and calibration screens
7. Testing strategy

Ask for approval before starting implementation.