# Gyro Remote Control - Laptop Daemon

A Python daemon for Linux Mint that receives WebSocket messages and injects OS input via ydotool/xdotool.

## Architecture

This is Agent 2's workspace (Plan-Review-Execute mode).

### Key Features:

- **WebSocket Server**: websockets with shared-secret token auth
- **Input Injection**: ydotool (Wayland) + xdotool (X11 fallback), auto-detection
- **Protocol**: Uses protocol/spec.md schema for WebSocket messages
- **Mapping**: JSON config for gesture-to-action mapping
- **Persistance**: Stores pairing secret in ~/.config/gyro-remote/
- **System Integration**: Runs as systemd user service
- **Audit**: Logs all input injection events for debugging
- **Safety**: Plan-Review-Execute ensures safety before touching OS input layer

### Protocol Compliance:

All WebSocket messages must conform to `protocol/spec.md`:
- `cursor_delta`: {dx, dy, sensitivity} → relative mouse movement
- `gesture_event`: {gesture, confidence, data} → mapped via config
- `calibrate`: {} → (handled by phone app)
- `ack`: {message_id, status, error} → message acknowledgment

### Default Action Mapping:
```json
{
  "flick_left": "workspace_switch_left",
  "flick_right": "workspace_switch_right", 
  "twist": "volume_toggle",
  "jerk": "play_pause"
}
```

### Safety Concerns (Plan-Review-Execute):

- Runaway cursor/mouse movement
- Permission issues with uinput/systemd
- Wayland vs X11 compatibility

### Implementation Plan Required:

Before writing any code, produce a comprehensive plan that includes:
1. Python project structure
2. WebSocket server implementation with auth
3. uinput/xdotool integration approach
4. Input safety validation and throttling
5. systemd user service setup
6. Configuration management
7. Logging and debugging system

Flag any potential safety concerns or permission issues before proceeding.
