{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Gyro Remote Control Protocol",
  "description": "WebSocket message schema for gyro-based remote control between phone app and daemon",
  "type": "object",
  "required": ["type"],
  "properties": {
    "type": {
      "type": "string",
      "enum": ["cursor_delta", "gesture_event", "calibrate", "ack"],
      "description": "Type of WebSocket message"
    },
    "timestamp": {
      "type": "number",
      "description": "Unix timestamp in milliseconds"
    },
    "device_id": {
      "type": "string",
      "description": "Unique identifier for the phone device"
    },
    "cursor_delta": {
      "type": "object",
      "properties": {
        "dx": { "type": "number", "description": "Horizontal delta change in pixels" },
        "dy": { "type": "number", "description": "Vertical delta change in pixels" },
        "sensitivity": { "type": "number", "default": 1.0, "description": "Sensitivity multiplier" }
      },
      "required": ["dx", "dy"]
    },
    "gesture_event": {
      "type": "object",
      "properties": {
        "gesture": {
          "type": "string",
          "enum": ["flick_left", "flick_right", "twist", "jerk"],
          "description": "Type of gesture detected"
        },
        "confidence": {
          "type": "number",
          "minimum": 0,
          "maximum": 1,
          "description": "Confidence score of gesture detection (0-1)"
        },
        "data": {
          "type": "object",
          "description": "Additional gesture-specific data"
        }
      },
      "required": ["gesture", "confidence"]
    },
    "calibrate": {
      "type": "object",
      "description": "Calibration command to zero gyro bias"
    },
    "ack": {
      "type": "object",
      "properties": {
        "message_id": {
          "type": "string",
          "description": "ID of the message being acknowledged"
        },
        "status": {
          "type": "string",
          "enum": ["ok", "error"],
          "description": "Acknowledgement status"
        },
        "error": {
          "type": "string",
          "description": "Error message if status is 'error'"
        }
      },
      "required": ["message_id", "status"]
    }
  }
}
